1. ## RBAC
  * RBAC is the idea of assigning system access to users based on their role in an organization.
    * users grouped into roles based on common job responsibilities and system access needs.
  * Account owners can create up to 100 users, each with their own password, secret question and answer, and API key.
  * RBAC gives customers a greater degree of control over cloud resource use, with an additional layer of system security.
1.1. ## What types of users does RBAC have?
  * Account owner - The account owner is the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner.
  * Account user - The account user is a user who has been added by the account owner and has been assigned to specific product or account roles.
1.2. ## What actions are restricted to the account owner?
  * Create new users, modify existing users, and delete users.
  * Make changes to contacts, including the billing contact.
1.3. Custom Roles
  * **Product:admin** - The Product Admin role has permissions to create, read, update, and delete resources for the designated product.
  * **Product:creator**- The Product Creator role has permissions to create, read, and update resources for the designated product. This role cannot delete a resource. All destructive actions are prohibited.
  * **Product:observer** - The Product Observer role has permissions to read given resources for the designated product. This role is read-only.
2. ## What is the benefit of role based access control?
  * It is much easier to audit user rights, and to correct any issues identified.
3. RBAC vs. ABAC vs. ACL
  * **Access control lists (ACL)** — An ACL is a means of defining access rights by a given user or user group, to a specific object, such as a document.
  * **Attribute-based access control (ABAC)** — ABAC, sometimes known as policy-based access control, can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted.
  * RBAC arguably offers a more simplified and manageable approach, given that the privileges of a user in a given position are granted with a simple effort, to all others in the same role.  These methods can, however, be used in tandem to increase control.
4. ## What are the contact types in the Cloud Control Panel?
  * Contact types are similar to tags. Using contact types can help account owners manage users. The Cloud Control Panel offers the following contact types:
    * **Primary** - This contact type is automatically assigned to the owner of the account. Each account has a single Primary contact.
    * **Billing** - This contact type is automatically assigned to the account and populated with the billing address for the account. There is one Billing contact per account. You don’t need to assign a username to the Billing contact.
    * **Administrative** - This contact type is assigned to users who primarily handle administrative duties such as billing and payments. Administrative contacts do not receive technical alerts from our automated systems. No specific account implications come with this role. For example, when an administrative user changes their address, the change does not affect the billing address for the account.
    * **Technical** - This contact type is assigned to users who primarily perform technical tasks. These users receive monitoring alerts by default.
5. ## When do I need to implement RBAC?
  * Implement RBAC when you want to achieve the following results:
    * Minimize downtime and accidental changes to cloud resources by restricting account access to only a few people.
    * Help prevent unauthorized access to cloud products by assigning each user their own credentials.
    * Synchronize cloud product access with the functions of an employee’s job.