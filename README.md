# Smiles Dental Hub

**Academic Group Project** · September 2025–May 2026

Our Software Engineering II team designed a clinic system that connects patient registration, queue management, and clinical records.

## My Role & Contributions

**Kerr Lawrence T. Atabelo · Systems Analyst**

I joined client discussions and mapped how staff register patients and retrieve records. I helped clarify staff access requirements and contributed to process and entity–relationship diagrams.

[Original team repository](https://github.com/smilesdentalhubclinic-png/DentalPatientRecord)

## Patient registration form

![Patient registration form](screenshots/dental.jpg)

The team’s registration form shows the workflow I helped document, from patient information to review and authorization. This local preview uses an empty form.

## A visit through the system

| Stage | What the system supports |
| --- | --- |
| Registration | Verify registration requests and check for duplicate patient identities. |
| Check-in | Track patients waiting in the clinic queue. |
| Care | Maintain patient histories, service records, and supporting documents. |
| Review | Use audit logs to trace changes to records. |

## Engineering focus

Patient identity matters across the entire workflow. For example, a returning patient should be associated with their existing history when they enter the queue. The project includes SQL changes for identity checks, record imports, and audit logging.

This showcase describes the team’s work. It contains no patient data, clinical documents, or application source code.
