
The `ObjectFactory` class is the primary holder and creator of model object information and is responsible for:
* Retrieving overall third-party model Interfaces and passing them to relevant second level factories (material, members, nodes, result)
* Managing creation of objects (including the comparison of existing objects).
* Cache of previously Imported data. Required for implementing persistence and syncing.
The ObjectFactory and its dependencies can differ depending on the type of integration and the features the developer wishes to implement. For example, syncing and persistence will require different requirements than applications that do not want to implement these features. 

## Rstab Object Factory Implementation

The code below defines the [`ObjectFactory`](https://github.com/idea-statica/ideastatica-public/blob/main/src/bim-links/rstab/IdeaRstabPlugin/Factories/ObjectFactory.cs) class. The class implements the IObjectFactory interface which is specific to Rstab. It also implements the `IDataCache` interface as it is responsible for managing the data storage of objects which are already available in the open project. 

* The object factory provides a list of methods that retrieve BimApi objects from their respective DataStorage. If the object does not exist in the storage then that object is created using the appropriate Factory and then stored. 

```csharp
using Dlubal.RSTAB8;
using IdeaRstabPlugin.BimApi;
using IdeaRstabPlugin.Geometry;
using IdeaRstabPlugin.Providers;
using IdeaStatiCa.BimApi;
using IdeaStatiCa.BimImporter;
using IdeaStatiCa.Plugin;
using System;
using System.Collections.Generic;

namespace IdeaRstabPlugin.Factories
{
    /// <summary>
    /// Factory class mainly for creating BimApi objects from RSTAB objects.
    /// </summary>
    internal class ObjectFactory : IObjectFactory, IDataCache
    {
        private readonly static IPluginLogger _logger = LoggerProvider.GetLogger("bim.rstab.factories");

        private static readonly IIdeaObjectComparer _comparer = new IIdeaObjectComparer();

        private static readonly IdeaMaterialEqualityComparer _materialEqualityComparer = new IdeaMaterialEqualityComparer();

        private readonly ObjectStorage<IIdeaMember1D> _members = new ObjectStorage<IIdeaMember1D>(_comparer);
        private readonly ObjectStorage<IIdeaNode> _nodes = new ObjectStorage<IIdeaNode>(_comparer);
        private readonly ObjectStorage<IIdeaCrossSection> _crossSections = new ObjectStorage<IIdeaCrossSection>(_comparer);
        private readonly ObjectStorage<IIdeaMaterial> _materials = new ObjectStorage<IIdeaMaterial>(_materialEqualityComparer);

        private readonly ObjectStorage<IIdeaLoadCase> _loadcases = new ObjectStorage<IIdeaLoadCase>(_comparer);
        private readonly ObjectStorage<IIdeaLoadCase> _loadcasesNl = new ObjectStorage<IIdeaLoadCase>(_comparer);
        private readonly ObjectStorage<IIdeaLoadGroup> _loadgroup = new ObjectStorage<IIdeaLoadGroup>(_comparer);
        private readonly ObjectStorage<IIdeaCombiInput> _combiinput = new ObjectStorage<IIdeaCombiInput>(_comparer);

        private readonly IModel _model;
        private readonly IModelData _modelData;
        private readonly ILoads _rfLoads;
        private readonly IFactory<ICrossSection, IIdeaCrossSection> _crossSectionFactory;
        private readonly IFactory<IMaterial, IIdeaMaterial> _materialFactory;

        private readonly IElementFactory _elementFactory;
        private readonly ResultsFactory _resultsFactory;
        private readonly IModelDataProvider _modelDataProvider;
        private readonly IImportSession _importSession;
        private readonly ILoadsProvider _loadsProvider;
        private readonly IResultsProvider _resultsProvider;

        public IList<int> ids = new List<int>();
        public IList<IIdeaLoadCase> notExclusiveIds = new List<IIdeaLoadCase>();
        public IList<IIdeaLoadCase> permanentIds = new List<IIdeaLoadCase>();
        public IList<IIdeaLoadCase> variableIds = new List<IIdeaLoadCase>();
        public IList<IIdeaLoadCase> cyclicIds = new List<IIdeaLoadCase>();
        public IList<IIdeaLoadCase> differentRelationLC = new List<IIdeaLoadCase>();

        public ObjectStorage<IIdeaLoadGroup> LoadGroup { get { return _loadgroup; } }

        /// <summary>
        /// ObjectFactory
        /// </summary>
        /// <param name="model"></param>
        public ObjectFactory(IModel model, IModelDataProvider modelDataProvider, ILinesAndNodes linesAndNodes,
            ILoadsProvider loadsProvider, IResultsProvider resultsProvider, IImportSession importSession)
        {
            _model = model;
            _importSession = importSession;

            _modelDataProvider = modelDataProvider;
            _loadsProvider = loadsProvider;
            _resultsProvider = resultsProvider;

            using (new LicenceLock(_model))
            {
                _modelData = model.GetModelData();
                _rfLoads = model.GetLoads();
            }

            _crossSectionFactory = new CrossSectionFactory();
            _materialFactory = new MaterialFactory();

            _resultsFactory = new ResultsFactory(this, resultsProvider, importSession);
            _elementFactory = new ElementFactory(modelDataProvider, linesAndNodes, this, _importSession);
        }

        public void Clear()
        {
            _logger.LogDebug("Flushing all object caches.");

            _members.Clear();
            _nodes.Clear();
            _crossSections.Clear();
            _loadcases.Clear();
            _loadgroup.Clear();
            _combiinput.Clear();
        }

        public IIdeaMember1D GetMember(int memberNo)
        {
            _logger.LogTrace($"ObjectFactory.GetMember({memberNo})");

            return _members.GetOrCreate(memberNo,
                () =>
                {
                    _resultsProvider.Prefetch(memberNo);
                    return new RstabMember(this, _modelDataProvider, _resultsFactory, _elementFactory, memberNo);
                });
        }

        public IIdeaCrossSection GetCrossSection(int cssNo)
        {
            _logger.LogTrace($"ObjectFactory.GetCrossSection({cssNo})");

            return _crossSections.GetOrCreate(cssNo,
                () => _crossSectionFactory.Create(this, _importSession, _modelData.GetCrossSection(cssNo, ItemAt.AtNo)));
        }

        public IIdeaNode GetNode(int nodeNo)
        {
            _logger.LogTrace($"ObjectFactory.GetNode({nodeNo})");

            return _nodes.GetOrCreate(nodeNo,
                () => new RstabNode(_importSession, _modelDataProvider, nodeNo));
        }

        public IIdeaLoadCase GetLoadCase(int loadCaseNo)
        {
            _logger.LogTrace($"ObjectFactory.GetLoadCase({loadCaseNo})");

            return _loadcases.GetOrCreate(loadCaseNo,
                () => new RstabLoadCase(this, _loadsProvider, loadCaseNo));
        }

        public IIdeaLoadGroup GetLoadGroup(int lgNo)
        {
            _logger.LogTrace($"ObjectFactory.GetLoadGroup({lgNo})");

            return _loadgroup.GetOrCreate(lgNo,
                () => new RstabLoadGroup(_model, this, lgNo));
        }

        public IIdeaCombiInput GetResultCombiInput(int no)
        {
            _logger.LogTrace($"ObjectFactory.GetCombiInput({no})");

            return _combiinput.GetOrCreate(no,
                () => new RstabCombiInput(_model, this, _rfLoads.GetResultCombination(no, ItemAt.AtNo)));
        }

        public IIdeaLoadCase GetLoadCaseNonLin(int lgNo)
        {
            _logger.LogTrace($"ObjectFactory.GetLoadCaseNonLin({lgNo})");

            return _loadcasesNl.GetOrCreate(lgNo,
                () => new RstabLoadCaseNonLinear(this, _loadsProvider, lgNo));
        }

        public IIdeaMaterial GetMaterial(int materialNo)
        {
            _logger.LogTrace($"ObjectFactory.GetMaterial({materialNo})");

            return _materials.GetOrCreate(materialNo,
                () => _materialFactory.Create(this, _importSession, _modelData.GetMaterial(materialNo, ItemAt.AtNo)));
        }

        public IIdeaLoading GetLoading(Loading loading)
        {
            switch (loading.Type)
            {
                case LoadingType.LoadCaseType:
                    return GetLoadCase(loading.No);

                case LoadingType.LoadCombinationType:
                    return GetLoadCaseNonLin(loading.No);

                case LoadingType.ResultCombinationType:
                    return GetResultCombiInput(loading.No);

                default:
                    throw new ArgumentException();
            }
        }
    }
}
```

## Object Storage 

The [`ObjectStorage`]() class tracks the storage of particular objects which are to be stored as a part of the `ObjectFactory`. It stores a dictionary of the objects by their hashcode. As objects are selected and created in the checkbot selection workflow they are stored here, not to be replicated if re-selected. 

* The `ObjectStorage` constructor takes an `IEqulityComparer` which is used to define how objects in the object storage class are compared which compares duplicate objects hashcodes. Looking at the above `ObjectFactory` code, An Idea Object `IIdeaComparer` implementation of the `IEquilityComparer` is defined. 
* The exception to this here is the material comparison. I unique comparison object `IMaterialComparer` is defined for material comparison and this ensures that both the Id and Name of the objects match to ensure equality.

```csharp
using IdeaStatiCa.Plugin;
using System;
using System.Collections.Generic;

namespace IdeaRstabPlugin.Factories
{
    /// <summary>
    /// Storage of objects. It track objects' changes by their hash codes.
    /// </summary>
    /// <typeparam name="T">Type to store</typeparam>
    public class ObjectStorage<T>
    {
        private readonly static IPluginLogger _logger = LoggerProvider.GetLogger("bim.rstab.factories");

        private readonly Dictionary<int, (int hashCode, T obj)> _objects = new Dictionary<int, (int, T)>();
        private readonly IEqualityComparer<T> _equalityComparer;

        /// <summary>
        /// Create an instance of ObjectStorage.
        /// </summary>
        /// <param name="comparer">Comparer </param>
        public ObjectStorage(IEqualityComparer<T> comparer)
        {
            _equalityComparer = comparer;
        }

        /// <summary>
        /// Create an instance with a default comparer.
        /// </summary>
        public ObjectStorage() : this(EqualityComparer<T>.Default)
        {
        }

        /// <summary>
        /// Removes all stored objects.
        /// </summary>
        public void Clear()
        {
            _objects.Clear();
        }

        /// <summary>
        /// Return number of objects.
        /// </summary>
        public int Count()
        {
            if (_objects != null)
            {
                return _objects.Count;
            }
            return 0;
        }

        /// <summary>
        /// Get or create a new object by given <paramref name="index"/>.
        /// If object does not exist it creates it by given <paramref name="factory"/> function.
        /// If a hash code of the stored object has changed it is recreated.
        /// </summary>
        /// <param name="index">Index</param>
        /// <param name="factory">Object factory</param>
        /// <returns>Stored or newly created object</returns>
        public T GetOrCreate(int index, Func<T> factory)
        {
            if (_objects.TryGetValue(index, out var pair))
            {
                if (pair.hashCode == _equalityComparer.GetHashCode(pair.obj))
                {
                    _logger.LogDebug($"Instance of {nameof(T)} for id {index} exists, reusing");

                    return pair.obj;
                }

                _logger.LogDebug($"Instance of {nameof(T)} for id {index} already exists but hash codes do not match");
            }

            _logger.LogDebug($"Creating new {nameof(T)} for id {index}");

            T obj = factory();
            _objects[index] = (_equalityComparer.GetHashCode(obj), obj);

            return obj;
        }
    }
}

```

## Comparers

The `IIdeaComparer` can be found in the BimImporter Package. This is a simple comparison that compares object ids.

In the instance of Rstab, a special comparison was created to compare materials which does a comparison based on id and name. This is shown below:


```csharp
using IdeaStatiCa.BimApi;
using System.Collections.Generic;

namespace IdeaRstabPlugin.Factories
{
    /// <summary>
    /// Equality comparer for <see cref="IIdeaMaterial"/>. Comparison is done based on Id and Name.
    /// </summary>
    internal class IdeaMaterialEqualityComparer : IEqualityComparer<IIdeaMaterial>
    {
        public bool Equals(IIdeaMaterial x, IIdeaMaterial y)
        {
            return x.Id == y.Id && x.Name == y.Name;
        }

        public int GetHashCode(IIdeaMaterial obj)
        {
            return obj.Id.GetHashCode() + 21 * obj.Name.GetHashCode();
        }
    }
}

```
