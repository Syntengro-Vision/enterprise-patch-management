# enterprise-patch-management
System uses calendar-based logic to differentiate between OS (Week 3) and Software (Week 4) maintenance cycles, delivering targeted Teams notifications and automatically generating an immutable audit log in SharePoint. This directly addresses CMMC Level 2 requirements for documented system maintenance and accountability.


Professional Context: Developed during tenure as Senior Systems Administrator for a defense-contracting consultancy to align internal IT operations with CMMC Level 2 (NIST SP 800-171) standards.

The Problem: Fragmented manual reminders led to "alert fatigue," inconsistent patching windows, and a lack of documented evidence for audits.

The Solution: A unified Power Automate orchestration engine that centralizes OS and Software patching cycles into a single, auditable workflow.


Key Technical Achievements:

Architected a Single-Flow Logic: Replaced multiple standalone triggers with a unified Switch-based architecture to reduce administrative overhead.

Dynamic Maintenance Windows: Implemented complex expressions to differentiate between the 3rd week (OS) and 4th week (Software) of the month automatically.

Compliance Audit Logging: Engineered an automated logging system that captures real-time metadata (Timestamp, Admin, Patch Type) into a SharePoint-based Ledger for auditor-ready reporting.

Localized Time Logic: Utilized specialized Power Automate expressions to convert UTC data to Pacific Standard Time (PST), ensuring log accuracy for local operations in San Diego, CA.


🔒 Senior Admin Security Note
When you add this to GitHub, do not include:

Real SharePoint site URLs.

Actual SOP document links.

Specific Team or Channel IDs.
