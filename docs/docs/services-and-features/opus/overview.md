# Overview

AvePoint Opus Public APIs extend the capabilities of AvePoint Opus in the following areas:

- System Integration and Content Lifecycle Management

    The APIs integrate AvePoint Opus with external data storage systems to support end-to-end content lifecycle management.

- In-Place Restoration and Post-Restore Retention Management

    The APIs support restoring archived data to its original locations in SharePoint Online, OneDrive, and Microsoft Teams & Groups. They also allow you to configure retention periods for restored data in archive storage, helping control how long the data remains available and optimize storage usage.

    Before restoring archived content, you can configure site mappings to define the relationships between source and target site collections. This is useful when site collection URLs change and archived content needs to be restored to different site collections.

- Site Metrics Report for BI Tools

    The APIs support generating site metrics reports for multiple SharePoint Online site collections and saving them to a specified document library. Each report includes metadata for documents and items in libraries and lists that contain a classification column. The report is exported as a SQLite database (.db) file for integration with BI tools such as Power BI.
    
