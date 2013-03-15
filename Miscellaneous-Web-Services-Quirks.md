### Tasks
* If you assign a contact without a company on a task, creating the task will fail with `Invalid contact reference key CONTACT_INTERNAL_ID for company &lt;NULL&gt;.`
* If you assign a contact with a company (customer) whose does not have you listed as a contact it will fail with `Invalid contact reference key CONTACT_INTERNAL_ID for company CUSTOMER_INTERNAL_ID.`
* The `ContactList` field on a Task comes in as very strange XML when both a contact & a customer are specified. In the GUI, only customers are listed, but in the SOAP the assigned contact will be listed as well.