
# **Project documentation**

This application is part of Urban Planning Tools(UPT)

## **Architectural and Sequence diagrams relation**

The next table shows the relation between the components in the architectural diagram and the sequence diagrams

|Sequence element|Architectural element|
|---|---|
|UPT Frontend|Oskari-frontend|
|UPT Backend|Oskari-server|
|UPT Distance| Distance Module, Linux Server, PostGIS Database 2|
|UPT Database|PostGIS Database 1|

## **Architectural diagram of UPT**

This image shows the architectural diagram of the UPT

![Architectural diagram](UrbanPlanningTools.svg)

## **Sequence diagrams**

---

### **Suitability**

---

#### **ST Layers**

![ST Layers](RegisterSTLayer.svg)

Classes used in this diagram:

- LayersSTHandler
- STLayersHandler

---

#### ST Filters

![Register ST Filter](RegisterSTFilters.svg)

Classes used in this diagram:

- LayersSTHandler
- STFiltersHandler

---

#### ST Settings

![Register ST Settings](STSettings.svg)

Classes used in this diagram:

- LayersSTHandler
- STSettingsHandler

---

#### ST Index evaluation

![Register ST  Index evaluation](STIndexEvaluation.svg)

Classes used in this diagram:

- LayersSTHandler
- STFiltersHandler

---

#### Distance module

![Data management](DistanceEvaluation.svg)

Classes used in this diagram:

- LayersSTHandler
- STFiltersHandler

---

### Urban Performance

---

#### UP Assumptions management

![Import assumptions](AssumptionsManagement-ImportCSV.svg)

Classes used in this diagram:

- UPAssumptionsCSVHandler

---

#### Calculus module manager

![Calculus module manager](CalculusModuleManager.svg)

Classes used in this diagram:

- UPCalculusModulesInstallerHandler

#### UP Data management import data

![Assing Data to Scenario](DataManagement-AssignDataToScenario.svg)

Classes used in this diagram:

- LayersUPHandler
- CopyDataHandler

---

#### Scenario management delete data

![Data management](DataManagement-DataDeletion.svg)

Classes used in this diagram:

- LayersUPHandler
- CopyDataHandler

---

#### Scenario management

![Scenario management](ScenarioManagement-ScenarioCreation.svg)

Classes used in this diagram:

- LayersUPHandler
- UPScenarioHandler

---

![Scenario management](ScenarioManagement-ScenarioDeletion.svg)

Classes used in this diagram:

- LayersUPHandler

---

![Scenario management](ScenarioManagement-ScenarioEvaluation.svg)

Classes used in this diagram:

- ScenarioUPHandler

---

![Scenario management](ScenarioManagement-ScenarioListing.svg)

Classes used in this diagram:

- UPScenarioHandler

---
## **ERD Database**

All tables with st_, up_ and upt_ prefixes are new tables created on top of Oskari's database.
![ERD Database](https://raw.githubusercontent.com/wiki/miguel-capsus/UPT-Server-Extension/UPT_DB.svg)

