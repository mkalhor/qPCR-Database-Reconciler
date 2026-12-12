**Overview**
Previously, qPCR run results were manually copied and pasted into a reference database. Manual data entry carries inherent risks of mismatches. This repository contains a script/notebook designed to automate checking, normalizing, and reconciling qPCR outputs against the database before committing updates.

**What the Workflow Does**
* Input Standardization: Cleans and normalizes key fields (such as sample IDs) so records can be compared reliably.
* Discrepancy & Error Detection: Flags mismatches, missing entries, or unexpected values between the qPCR output and the database.

**Notes on Scope**
This workflow was developed as a practical quality-control step around manual qPCR-to-database updates, focusing on catching common matching errors rather than replacing full laboratory information systems.

**Synthetic Data & Privacy Note**
All sample identifiers, target labels, and `Ct` values in this repository are **synthetic/simulated data** created solely for demonstration and testing purposes. No real project data or confidential information is included.

