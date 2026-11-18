# Author
- Phillip De Guzman

# User Roles and Permissions

Silver-BevOS uses a Role-Based Access Control (RBAC) system to manage user access and permissions. Each user is assigned a role that determines which features and operations they can access within the application.

## Administrator

Administrators have the highest level of access and are responsible for managing the application and its users.

**Permissions:**
- Access all application features.
- Create, edit, and delete user accounts.
- Assign and manage user roles.
- View and manage deals.
- Access customer and supplier information.
- Manage deal-related records and information.
- Access administrative functionality.

## Manager

Managers oversee deals and related business activities and have access to operational features.

**Permissions:**
- View and manage deals.
- Edit deal information, including deal name, customer, status, target date, and notes.
- View customer and supplier information.
- Access deal-related records, including quotes, purchase orders, invoices, and documents.
- Monitor deal status history and activities.
- Access management features available to their assigned role.

## Staff

Staff members have access to the features necessary to perform their day-to-day responsibilities.

**Permissions:**
- View deals and associated information.
- Access relevant customer and supplier information.
- View deal-related records and documents.
- Review deal notes, status history, and activities.
- Perform operations permitted by their assigned role.

## Access Control

Silver-BevOS uses Django's backend authentication and authorization to enforce access restrictions. The frontend may hide or display features depending on the user's role, but the backend remains responsible for validating permissions before allowing protected operations.

This approach helps prevent unauthorized users from accessing administrative functionality or performing operations outside their assigned responsibilities.