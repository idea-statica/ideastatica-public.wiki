Implementation of the ApplicationBIM class provides methods to enable file transfer between the Third-party application and Checkbot. It also can handle persistence between Checkbot sessions.

In the Rstab PlugIn, the following files relate to the Implementation of the `ApplicationBIM` abstract class from IdeaStatiCa.Plugin:

* [BimApiApplication.cs](https://github.com/idea-statica/ideastatica-public/blob/main/src/bim-links/rstab/IdeaRstabPlugin/BimApiApplication.cs)
* [RstabApplication.cs](https://github.com/idea-statica/ideastatica-public/blob/main/src/bim-links/rstab/IdeaRstabPlugin/RstabApplication.cs)

## Rstab ApplicationBIM Implementation

First, Create the BimApiApplication.cs which defines the base `BimApiApplication` class:

* This is a rather generic file and will be relevant to most plug-ins using the full suite of the functionality of the Checkbot BIM Links.
* It provides access to the importing events such as ImportStarted, SychroizationStarted, and Import Finished.

### Persistence

The BimApiApplication class manages the multi-session persistence for us.

Persistence aims to serve the update and syncing functionality in the IDEAStatiCa Checkbot App between connected sessions of a third-party application.
The `BimImporter` provides a way to manage persistence on imported objects through an [IIdeaPersistanceToken](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaStatiCa.BimApi/IIdeaPersistenceToken.cs) on a [`IIdeaPersistenceObject`](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaStatiCa.BimApi/IIdeaPersistentObject.cs). The IIdeadPersistenceToken is an empty interface but is implemented in the abstract class [`AbstractPersistenceToken`] which is defined in the `BimImporter.Persistence` namespace.

Each plug-in should create there own implementation of the AbstractPersistanceToken. In Rstab a PersistenceToken class is created which links the Node/Member No with the Persistence Token. The [TokenType](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaStatiCa.BimImporter/Persistence/TokenObjectType.cs) is defined in the BimImporter and can be either Node or Member. Persistence typically applies to Geometry such as Nodes and Members and allows these to be rebuilt at any time. When implementing the BimApi the use of these persistence tokens will be explained.

```csharp
using IdeaStatiCa.BimImporter.Persistence;

namespace IdeaRstabPlugin
{
	/// <summary>
	/// Stores object type and number for recreating the object at any time.
	/// </summary>
	internal class PersistenceToken : AbstractPersistenceToken
	{
		/// <summary>
		/// RSTAB Number
		/// </summary>
		public int No { get; set; }

		public PersistenceToken(TokenObjectType tokenType, int no)
		{
			Type = tokenType;
			No = no;
		}
	}
}

```

The BimImporter has a [`Project`](https://github.com/idea-statica/ideastatica-public/blob/main/src/IdeaStatiCa.BimImporter/Project.cs) class that handles the generic persistence of different data types. 

```csharp
using IdeaRS.OpenModel;
using IdeaStatiCa.BimApi;
using IdeaStatiCa.BimImporter;
using IdeaStatiCa.BimImporter.Persistence;
using IdeaStatiCa.Plugin;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Xml;
using System.Xml.Serialization;

namespace IdeaRstabPlugin
{
    public abstract class BimApiApplication : ApplicationBIM
    {
        private readonly static IPluginLogger _logger = LoggerProvider.GetLogger("ideastatica.IdeaRstabPlugin.bimapiapplication");

        private const string PersistencyStorage = "bimapi-data.json";

        private readonly IBimImporter _bimImporter;
        private readonly JsonPersistence _jsonPersistence;
        private readonly Project _project;
        private readonly string _persistencyStoragePath;
        private readonly string _workingDirectory;

        protected event Action<CountryCode, RequestedItemsType> ImportStarted;

        protected event Action<IEnumerable<IIdeaObject>> SychronizationStarted;

        protected event Action ImportFinished;

        public BimApiApplication(
            IPluginLogger logger,
            IIdeaModel ideaModel,
            IObjectRestorer objectRestorer,
            IGeometryProvider geometryProvider,
            string workingDirectory)
        {
            _workingDirectory = workingDirectory;
            _persistencyStoragePath = Path.Combine(workingDirectory, PersistencyStorage);

            _jsonPersistence = new JsonPersistence();
            if (File.Exists(_persistencyStoragePath))
            {
                using (FileStream fs = new FileStream(_persistencyStoragePath, FileMode.Open, FileAccess.Read, FileShare.Read))
                {
                    using (StreamReader streamReader = new StreamReader(fs))
                    {
                        _jsonPersistence.Load(streamReader);
                    }
                }
            }

            _project = new Project(logger, _jsonPersistence, objectRestorer);
            _bimImporter = BimImporter.Create(ideaModel, _project, logger, geometryProvider, new BimImporterConfiguration());

            ImportFinished += OnImportFinished;
        }

        private void OnImportFinished()
        {
            using (FileStream fs = new FileStream(_persistencyStoragePath, FileMode.Create, FileAccess.Write))
            {
                using (StreamWriter streamWriter = new StreamWriter(fs))
                {
                    _jsonPersistence.Save(streamWriter);
                }
            }
        }

        public override void ActivateInBIM(List<BIMItemId> items)
        {
            try
            {
                if (items == null || items.Count == 0)
                {
                    Deselect();
                    return;
                }

                Select(items.Where(x => x.Type != BIMItemType.BIMItemsGroup)
                    .Select(x => _project.GetBimObject(x.Id)));
            }
            catch (Exception e)
            {
                _logger.LogError("ActivateInBIM failed", e);
            }
        }

        protected override ModelBIM ImportActive(CountryCode countryCode, RequestedItemsType requestedType)
        {
            ImportStarted?.Invoke(countryCode, requestedType);
            try
            {
                ModelBIM modelBIM = null;

                if (requestedType == RequestedItemsType.Connections)
                {
                    modelBIM = _bimImporter.ImportConnections();
                }
                else
                {
                    modelBIM = _bimImporter.ImportMembers();
                }

#if DEBUG
                SaveModelBIM(modelBIM, Path.Combine(_workingDirectory, "iom_debug.xml"));
#endif

                return modelBIM;
            }
            catch (Exception e)
            {
                _logger.LogError("ImportActive failed", e);
                return null;
            }
            finally
            {
                ImportFinished?.Invoke();
            }
        }

        protected override List<ModelBIM> ImportSelection(CountryCode countryCode, List<BIMItemsGroup> items)
        {
            ImportStarted?.Invoke(countryCode, RequestedItemsType.Connections);
            SychronizationStarted?.Invoke(items
                .SelectMany(x => x.Items)
                .Select(x => _project.GetBimObject(x.Id)));

            try
            {
                return _bimImporter.ImportSelected(items);
            }
            catch (Exception e)
            {
                _logger.LogError("ImportSelection failed", e);
                return null;
            }
            finally
            {
                ImportFinished?.Invoke();
            }
        }

        protected abstract void Select(IEnumerable<IIdeaObject> objects);

        protected abstract void Deselect();

        private static void SaveModelBIM(ModelBIM modelBim, string path)
        {
            SaveXML(modelBim.Model, path);
            SaveXML(modelBim.Results, path);
            SaveXML(modelBim.Messages, path);
        }

        private static void SaveXML<T>(T data, string path)
        {
            if (data == null)
            {
                return;
            }

            XmlSerializer xs = new XmlSerializer(typeof(T));
            using (XmlTextWriter writer = new XmlTextWriter(path, Encoding.Unicode))
            {
                writer.Formatting = Formatting.Indented;
                xs.Serialize(writer, data);
            }
        }
    }
}

```

## Define Rstab Application

Secondly, define the RstabApplication.cs which will provide the bespoke functionality in relation to Rstab:

* The application Name should be specified here on the `ApplicationName` property.
* The IsCad() method can be overridden here to specify where the application is CAD-based or FEA-based. By default, it is FEA-based. I.E IsCAD() will return false;
* DataCache is imported here to manage what has already been imported into Checkbot
* Results retrieval is also managed here.

```csharp
using IdeaRstabPlugin.BimApi;
using IdeaRstabPlugin.Providers;
using IdeaRS.OpenModel;
using IdeaStatiCa.BimApi;
using IdeaStatiCa.BimImporter;
using IdeaStatiCa.BimImporter.Persistence;
using IdeaStatiCa.Plugin;
using System.Collections.Generic;
using System.Linq;

namespace IdeaRstabPlugin
{
    internal class RstabApplication : BimApiApplication
    {
        private readonly RstabModel _model;
        private readonly ImportSession _importSession;
        private readonly IResultsProvider _resultsProvider;

        private readonly List<IDataCache> _dataCaches = new List<IDataCache>();

        public RstabApplication(IPluginLogger logger, RstabModel model, IObjectRestorer objectRestorer, IGeometryProvider geometryProvider,
            IResultsProvider resultsProvider, ImportSession importSession, string workingDirectory)
            : base(logger, model, objectRestorer, geometryProvider, workingDirectory)
        {
            _model = model;
            _resultsProvider = resultsProvider;
            _importSession = importSession;

            ImportStarted += OnImportStarted;
            SychronizationStarted += OnSychronizationStarted;
        }

        public void AddDataCache(IDataCache dataCache)
        {
            _dataCaches.Add(dataCache);
        }

        protected override string ApplicationName => "RSTAB";

        protected override void Deselect()
        {
            _model.DeselectObjects();
        }

        protected override void Select(IEnumerable<IIdeaObject> objects)
        {
            _model.SelectObject(objects);
        }

        private void OnImportStarted(CountryCode countryCode, RequestedItemsType requestedItems)
        {
            _importSession.Setup(countryCode, requestedItems);

            foreach (IDataCache dataCache in _dataCaches)
            {
                dataCache.Clear();
            }
        }

        private void OnSychronizationStarted(IEnumerable<IIdeaObject> objects)
        {
            foreach (RstabMember member in objects.OfType<RstabMember>())
            {
                _resultsProvider.Prefetch(member.No);
            }
        }
    }
}
```

