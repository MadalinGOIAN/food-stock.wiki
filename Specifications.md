## Auth
- The system should let users create an account
- The system should authenticate and authorize the user
- The system should grant app permissions based on the user's role
- The system should let users delete their accounts

## Roles
1. Household owner
2. Resident

## Products
- Users should see products available in their household
- If the product is running low, they could mark it for the next grocery shopping
- Users should add products in their household

## Households
- Users could belong to multiple households
- The user that created a household will be automatically set as household owner
- Only household owners can edit/delete their household
- If a household loses all its members, the system should delete it

## Users
- Household owners could promote/demote other household members
- If a single-owner household loses it, ownership should be transferred to another member

## Invites
- An owner could send invites to another users to become members of its household
- If, on accept, the user does not exist, the system should trigger an account creation workflow