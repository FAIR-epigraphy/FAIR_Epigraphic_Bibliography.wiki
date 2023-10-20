# Approach

The pilot project employs the Zotero open source bibliographic software to host the core bibliography in a [public online library](https://www.zotero.org/groups/4858485/fair-epigraphy/library). The Zotero platform provides a wide range of tools to support bibliographic data interoperability and is supported by a large international community. However, there are several elements which Zotero currently does not support (or does not support outside of bespoke customisation of data fields), and which we consider necessary to facilitate bibliographic linked open data for the community. These include (but are not limited to):
* hierarchical relationships between bibliographic items;
* a sufficiently rich classification of bibliographic item types;
* the ability to record multiple abbreviations;
* the ability to record equivalent resources in other platforms;
* the ability to record additional semantically rich metadata such as VIAF identifiers for authors;
* and most importantly the maintenance of a unique and stable item identifier.

The pilot project therefore starts from the Zotero bibliography as the best tool to generate and maintain the bibliography, but then extends this with back-end resources and a web-interface. The web-front end is maintained in this github repository, and is accessible at <https://biblio.inscriptiones.org/>. The data is hosted on a server at the [Centre for the Study of Ancient Documents](https://www.csad.ox.ac.uk/home), University of Oxford. This is very much work-in-progress, and fuller information will be posted here soon, but the current interface already provides for search and export, as well as serving URIs for each item (e.g. <https://biblio.inscriptiones.org/epig10001219>).

# Framework
The FAIR Bibliography framework consists of several phases, as shown in the figure below.

<img width="700" alt="image" src="https://github.com/FAIR-epigraphy/FAIR_Epigraphic_Bibliography/assets/56230659/2f620065-6b1a-4115-85a3-828424e2ee3d">

We will discuss them one by one.
1. Initially, we started importing all the bibliography data from the AIEGL abbreviation dataset available here.
   1. Fetching data manually from the Word document was very time-consuming. 
1. We've created a VBA script for converting all bibliography data into CSV format. Here's the process:
   1. Initially, we identified various components by highlighting the text using different colours. For instance, in the provided illustration:
      - Yellow background indicates the Author.
      - Green is used for highlighting the Title.
      - Pink denotes the Date of Publication.
      - Turquoise is assigned to the Abbreviation Title.
      - Blue signifies the Place of Publication.
      - Red highlights the Editor if present in the record.

       <img width="700" alt="image" src="https://github.com/FAIR-epigraphy/FAIR_Epigraphic_Bibliography/assets/56230659/f68784ac-18c1-4fa1-bf5c-0601397d5873">

   1. Transform the Word document into a Macro-Enabled Word document to enable VBA script writing.
   1. Once the Word document is converted, you'll notice a new tab labeled "Developer." Click on this tab, and you'll have access to the Visual Basic tab for scripting.

       <img width="700" alt="image" src="https://github.com/FAIR-epigraphy/FAIR_Epigraphic_Bibliography/assets/56230659/53a6c04a-d569-40ae-adc2-ba1093f62e5b">

   1. Here is the VBA script 

       <img width="700" alt="image" src="https://github.com/FAIR-epigraphy/FAIR_Epigraphic_Bibliography/assets/56230659/5ce84a34-e7b0-41cc-9d91-8326d4913a26">

   1. Following the execution of the VBA script, the data is now available in CSV format with the '|' separator. You can download this data here.

       <img width="700" alt="image" src="https://github.com/FAIR-epigraphy/FAIR_Epigraphic_Bibliography/assets/56230659/9cb4ad9e-e977-454d-944e-3d976bfce407">

1. Once you have obtained the data file, you can import it into Zotero using the provided JavaScript code.
1. Subsequently, for data cleaning and verification, we enlisted the assistance of graduate students.
1. Following the cleaning and verification process, we imported all the Zotero data into our web application. This was necessary because Zotero lacks the capability to store:
   1.  Multiple abbreviations
   1. Author VIAF/ORCID/WikiData ID
   1. Meaningful bibliography types (e.g., Journal)
   1. Multiple relations, such as adding more URLs
   1. Parent/Child relationships (e.g., Volume, Part, Fascicle, Supplement)
   1. Stable bibliography URIs

To address these limitations, we developed a web application that incorporates the following technologies: 
1. Angular (JavaScript Framework) for front-end development
1. PHP for backend development
1. MySQL database
1. GraphDB for RDF data
1. Zotero API
