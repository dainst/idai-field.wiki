The German Archaeological Institute’s ([DAI](https://www.dainst.org)) take on a field research documentation system. 

# Introduction

Combining features of GIS, photo management, and database management systems in a unique and integrating manner, Field aims at facilitating archaeological workflows by reducing the overhead of using multiple systems. Developed in-house by the DAI’s information technology department, it targets the needs of the institute’s excavations, older ones as well as those to come. Due to the nature of its adjustable data model and the fact it is open source software, any interested third party is free to reuse and adjust it to their needs.

The main application is currently Field Desktop, with Field Mobile as an upcoming alternative still in early development. For the time being, if you are a researcher interested in using Field, we would suggest to first have a look at [Field Desktop](#Field-Desktop).

While it is possible to run just one Field Desktop installation for your project on a single machine, the strength of Field is its capability for automatic database- and filesyncing between different Field Desktop installations. You find some examples for syncing setups [below](#Syncing-network-examples).


# Field Desktop

![idai-field](https://github.com/dainst/idai-field/blob/7573b9011ff19256b2297da2eb574dd1aaf1fff0/desktop/img/README-1.png) 

Field Desktop is the main desktop (**MacOS**, **Windows** or **Linux**) application for collecting data.

## Installation

You can install the latest version of Field Desktop by downloading it from the [GitHub releases page](https://github.com/dainst/idai-field/releases/latest). Choose the installer for your operating system.

## Manual

See the application's internal [manual](https://github.com/dainst/idai-field/blob/master/desktop/src/manual/manual.en.md).

## Translations

If you would like to help translate Field Desktop into another language, please see [this Wiki page](Translating-Field-Desktop).

# Field Hub

For institutions that consider using Field Desktop, we would recommend setting up [Field Hub](Field-Hub) which may serve as a centralized syncing server for all your researchers.

# Syncing network examples

Here are some network topologies currently in use.

## <span style="color: #008B00;">Field Desktop</span> installations only

This setup does not require a Field Hub server installation. All researchers sync between their machines (laptops or desktop PCs) via local area network.

```mermaid
flowchart LR;
    A[Researcher A] <--> B[Researcher B];
    A[Researcher A] <--> C[Researcher C];
    C[Researcher C] <--> D[Researcher D];
    C[Researcher C] <--> E[Researcher E];
    A[Researcher A] <--> E[Researcher E];
    
    classDef default color:#fff
    style A fill:#008B00
    style B fill:#008B00
    style C fill:#008B00
    style D fill:#008B00
    style E fill:#008B00
```

## <span style="color: #008B00;">Field Desktop</span> installations and institution's <span style="color: #00008B;">Field Hub</span> server

If your institution wants to collect all research data centrally, you may setup a Field Hub server instance and let all your researchers sync to it.

```mermaid
flowchart LR;
    Hub[Field Hub Server] <--> A[Researcher A, Project A];
    Hub[Field Hub Server] <--> B[Researcher B, Project A];
    Hub[Field Hub Server] <--> C[Researcher C, Project B];
    Hub[Field Hub Server] <--> D[Researcher D, Project B];

    classDef default color:#fff
    style Hub fill:#00008B
    style A fill:#008B00
    style B fill:#008B00
    style C fill:#008B00
    style D fill:#008B00
```

## <span style="color: #008B00;">Field Desktop</span> installation as a pseudo proxy server

If bandwidth is a concern on excavation, you may also use a desktop PC or laptop on site running Field Desktop as a local 'pseudo server' to collect data and facilitate syncing to your institution's Field Hub server. This will reduce redundant upload/download bandwith usage compared to the topology variant above.

```mermaid
flowchart LR;
    Pseudo[Pseudo Server] <-->  Hub[Field Hub Server];
    Pseudo[Pseudo Server] <--> A[Researcher A];
    Pseudo[Pseudo Server] <--> B[Researcher B];
    Pseudo[Pseudo Server] <--> C[Researcher C];
    Pseudo[Pseudo Server] <--> D[Researcher D];

    classDef default color:#fff
    style Hub fill:#00008B
    style Pseudo fill:#008B00
    style A fill:#008B00
    style B fill:#008B00
    style C fill:#008B00
    style D fill:#008B00
```

## Mix and match

The topologies above can also be combined.

```mermaid
flowchart LR;
    Pseudo[Pseudo Server, Project A] <-->  Hub[Field Hub Server];
    Pseudo[Pseudo Server, Project A] <--> A[Researcher A, Project A];
    Pseudo[Pseudo Server, Project A] <--> B[Researcher B, Project A];
    Hub[Field Hub Server] <--> C[Researcher C, Project B];
    Hub[Field Hub Server] <--> D[Researcher D, Project B];
    A[Researcher A, Project A] <--> E[Researcher E, Project A];
    A[Researcher A, Project A] <--> F[Researcher F, Project A];
    G[Researcher G, Project A] <--> Hub[Field Hub Server];

    classDef default color:#fff
    style Hub fill:#00008B
    style Pseudo fill:#008B00
    style A fill:#008B00
    style B fill:#008B00
    style C fill:#008B00
    style D fill:#008B00
    style E fill:#008B00
    style F fill:#008B00
    style G fill:#008B00
```

# Post-project data usage

After field research documentation has been created using [Field Desktop](desktop), there are several ways to process or publish your data.
* Export CSV/GeoJSON/Shapefiles from within the Field Desktop application.
* Access the underlying CouchDB (Field Hub) or PouchDB (Field Desktop) directly. CouchDB provides its own [Rest API](https://docs.couchdb.org/en/3.2.0/api/index.html), but there also exist native libraries like [sofa](https://github.com/ropensci/sofa) for [R](https://www.r-project.org). An example sofa implementation by [Lisa Steinmann](https://orcid.org/0000-0002-2215-1243) can be found [here](https://github.com/lsteinmann/idaifieldR).
