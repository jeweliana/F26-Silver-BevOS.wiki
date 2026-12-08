**Authors:** Matt Kirby

# Overview of Approval Tracking

The Approval Tracking feature allows users to create, review, and track beverage packaging approval requests within BevOS. Users can monitor the status of approval requests, identify assigned reviewers, and associate requests with specific deals.

Approval Tracking provides a centralized location for managing approval requests throughout the beverage packaging process.

# Accessing Approval Tracking

1. Log in to BevOS using your account credentials.
2. Locate the navigation menu on the left side of the screen.
3. Select **Approvals**.
4. The Approval Tracking page will display the All Approvals table.

The All Approvals table displays the following information:

- **Deal Number:** The deal associated with the approval request.
- **Title:** The name of the approval request.
- **Approval Type:** The category of approval being requested.
- **Assigned Reviewer:** The individual responsible for reviewing the request.
- **Status:** The current status of the approval request.
- **Actions:** Available actions for managing the approval request.

<img width="1643" height="607" alt="image" src="https://github.com/user-attachments/assets/117ebafa-4593-4f3f-ac8b-4561130567e0" />
_Approval Tracking page displaying existing approval requests in the All Approvals table._

# Creating an Approval Request

Approval requests can be created for existing deals to obtain approval for various stages of the beverage packaging process.

To create an approval request:

1. Select **Approvals** from the left navigation menu.
2. Click **+ New Approval Request** in the upper-right corner of the All Approvals table.
3. Select an existing deal from the **Deal** dropdown menu.
4. Select the individual responsible for reviewing the request from the **Assigned Reviewer** dropdown menu.
5. Enter a descriptive title in the **Approval Title** field.
6. Select the appropriate category from the **Approval Type** dropdown menu.
7. Enter any additional information or instructions in the **Description** field.
8. Click **Submit Request** to submit the approval request.

Fields marked with an asterisk (*) are required. The Description field is optional.

To exit the form without submitting an approval request, click **Cancel**.

<img width="1622" height="503" alt="image" src="https://github.com/user-attachments/assets/3e2e840c-6994-4285-912a-8c9799b4dda4" />
_Create Approval Request form with completed approval request information._
Once the approval request has been successfully submitted, a confirmation message will appear below the form. The newly created request will appear in the All Approvals table with a status of **Pending**. The form will reset, allowing the user to create another approval request.

<img width="1646" height="892" alt="image" src="https://github.com/user-attachments/assets/5fd2d008-9478-4edb-b59d-23047c772f37" />
_Successfully submitted approval request displaying a Pending status and confirmation message._

# Viewing Approval Requests

Users can view existing approval requests and access additional information about individual requests through the All Approvals table.

To view an approval request:

1. Select **Approvals** from the left navigation menu.
2. Locate the desired approval request in the All Approvals table.
3. Click the **View** button in the Actions column corresponding to the desired request.

The Approval Details panel displays the following information:

- **Approval ID:** The unique identifier assigned to the approval request.
- **Deal Number:** The deal associated with the request.
- **Title:** The name of the approval request.
- **Approval Type:** The category of approval requested.
- **Status:** The current status of the request.
- **Description:** Additional information about what requires approval.
- **Requested By:** The user who created the request.
- **Assigned Reviewer:** The user responsible for reviewing the request.
- **Created At:** The date and time the request was created.
- **Last Updated:** The date and time the request was last modified.
- **Reviewed By:** The user who approved or rejected the request.
- **Reviewed At:** The date and time the request was reviewed.
- **Reviewer Comments:** Comments provided by the reviewer regarding their decision.

To exit the Approval Details panel, click the **Close** button in the upper-right corner.

<img width="1633" height="747" alt="image" src="https://github.com/user-attachments/assets/81bd9b7d-cfbf-4c12-87ff-a2b1023b6c61" />
_Approval Details panel displaying information for a pending approval request._

# Approving or Rejecting Requests

Authorized users can review pending approval requests and determine whether they should be approved or rejected.

To review an approval request:

1. Select **Approvals** from the left navigation menu.
2. Locate the pending approval request in the All Approvals table.
3. Click **View** in the Actions column.
4. Review the information displayed in the Approval Details panel.
5. Enter comments explaining the decision in the **Reviewer Comments** field.
6. Select one of the following actions:
   - **Approve:** Accept the approval request.
   - **Reject:** Decline the approval request.

Once a request has been approved, the Approval Details panel displays the updated status, the user who reviewed the request, the date and time of the review, and the reviewer comments.

The Approve and Reject buttons are no longer displayed after the request has been approved.

<img width="1627" height="508" alt="image" src="https://github.com/user-attachments/assets/2965bcd8-a7c3-4f8e-9cce-9b3a25bd6a0d" />
_Approval Details panel displaying an approved request with reviewer comments and review information._

When an approval request is rejected, its status changes to **Rejected**. The Approval Details panel displays the reviewer's identity, the date and time of the review, and any comments explaining the decision.

Once an approval request has been approved or rejected, the Approve and Reject buttons are no longer available.

<img width="1631" height="537" alt="image" src="https://github.com/user-attachments/assets/e7a88bc3-5972-4fa2-9eb9-3db2473b96e4" />
_Approval Details panel displaying a rejected request with reviewer comments and review information._

# Searching and Filtering Approval Requests

The Approval Tracking page provides search and filtering options to help users locate specific approval requests.

## Searching for Approval Requests

1. Select **Approvals** from the left navigation menu.
2. Locate the **Search approvals...** field above the All Approvals table.
3. Enter a search term using any of the following criteria:
   - Approval Title
   - Deal Number
   - Approval Type
   - Assigned Reviewer
4. Clear the search field to remove the search criteria.

## Filtering by Status

1. Locate the **Status** dropdown menu above the All Approvals table.
2. Select one of the following options:
   - **All Statuses:** Displays approval requests regardless of their status.
   - **Pending:** Displays requests awaiting a review decision.
   - **Approved:** Displays requests that have been approved.
   - **Rejected:** Displays requests that have been rejected.
3. Select **All Statuses** to remove the status filter.

<img width="1621" height="477" alt="image" src="https://github.com/user-attachments/assets/b2dd0719-a13c-44fe-b997-ddb6d0ca6148" />
_Available status filtering options in the All Approvals table._

When a status filter is applied, the All Approvals table displays only requests matching the selected status. The approval request counter updates to indicate the number of matching requests out of the total number of approval requests.

<img width="1635" height="352" alt="image" src="https://github.com/user-attachments/assets/b18d2497-b3e8-4161-83a1-d08cde9e999d" />
_All Approvals table filtered a display only approved requests._

As the user enters a search term, the All Approvals table displays matching approval requests. The approval request counter updates to reflect the number of matching results. Click the X in the search field to clear the search criteria.

<img width="1667" height="367" alt="image" src="https://github.com/user-attachments/assets/62732a72-094d-43a1-aa77-071849dfb5af" />
_All Approvals table displaying search results for the keyword "Summer."_

# Understanding Approval Statuses

Each approval request is assigned a status that indicates its current stage in the approval process.

- **Pending:** The approval request has been submitted and is awaiting a review decision.
- **Approved:** The approval request has been reviewed and accepted.
- **Rejected:** The approval request has been reviewed and declined.

All newly created approval requests are assigned a Pending status. Once an authorized user approves or rejects a request, its status is updated automatically.

Users can monitor the current status of each request through the All Approvals table or the Approval Details panel.

<img width="1633" height="491" alt="image" src="https://github.com/user-attachments/assets/18479686-7e0b-4986-bf33-6141c9fcc017" />
_All Approvals table displaying Pending, Approved, and Rejected approval requests._

# User Roles and Permissions

Approval Tracking uses role-based permissions to control who can review approval requests.

## Administrators

Administrators can review pending approval requests regardless of the assigned reviewer. They can approve or reject requests and provide comments explaining their decisions.

## Assigned Reviewers

Staff members assigned to an approval request can access the Approval Details panel, enter reviewer comments, and approve or reject pending requests.

## Review Restrictions

Only administrators and assigned reviewers are authorized to approve or reject a pending approval request.

Once an approval request has been approved or rejected, the review actions are no longer available. The reviewer's identity, review date and time, and reviewer comments remain available in the Approval Details panel for future reference.

<img width="1617" height="737" alt="image" src="https://github.com/user-attachments/assets/3d52a1c5-16c5-44c3-a251-ccf9ac508745" />
_Approval Details panel displaying available review actions for an assigned staff reviewer._