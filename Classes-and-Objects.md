The project uses the following classes:
- [[ReportConfig]] - Stores information about how to set up the generated reports. Closely linked to just about every other object in the program
- [[DataStore]] - Stores indicator data and has methods for getting queries from the lookup tables. The goal is to eventually have this object replaced with some form of database
- [[Report]] - The class that handles everything about what is on a generated report, including histogramming data, bar plotting it, and setting up header messages. This object's initialization takes almost everything it needs as parameters, so it's not very independent
- [[ReportGenerator]] - The object that handles auto-generation of reports