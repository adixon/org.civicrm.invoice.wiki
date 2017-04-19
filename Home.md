Welcome to the org.civicrm.invoice wiki!

The goal of this project it to fix and finish the core Invoice functionality.

The spec. defining the core functionality is here: https://wiki.civicrm.org/confluence/display/CRM/Producing+VAT+invoices

Aside from being able to quickly fix a couple of core bugs we've found recently, I'd also like to improve Invoicing by making "Invoice" an entity with a separate identify from the contribution record. This new extended concept would allow for invoice versions from the same contribution and keeping track of who has been sent what, when.

Other related issues:
https://wiki.civicrm.org/confluence/display/CRM/2017+issues+with+Sales+Tax+%28like+VAT%29+and+PDF+Sales+Tax+Invoices
https://issues.civicrm.org/jira/browse/CRM-20387
https://issues.civicrm.org/jira/browse/CRM-20408