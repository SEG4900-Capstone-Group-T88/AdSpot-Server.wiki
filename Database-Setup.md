# Entity Relationship Diagram
![ER Diagram](https://github.com/SEG4900-Capstone-Group-T88/AdSpot-Server/assets/60454878/5c605203-cbcb-4dc6-96ca-6c6ac15af934)

# Relational Database Schema
"Users" (
    "_UserId_",
    "Email",
    "Password",
    "FirstName",
    "LastName"
);

"Platforms" (
    "_PlatformId_",
    "Name"
);

“Connections" (
    "_UserId_",
    "_PlatformId_",
    "Handle",
    "Token",
    "TokenExpiration"
);

"OrderStatuses" (
    "_OrderStatusId_",
    "Name"
);

"Orders" (
    "_OrderId_",
    "OrderDate",
    "OrderStatusId",
    "ListingId",
    "UserId",
    "Price",
    "Description"
);

"ListingTypes" (
    "_ListingTypeId_",
    "Name",
    "PlatformId"
);

"Listings" (
    "_ListingId_",
    "PlatformId",
    "ListingTypeId",
    "UserId",
    "Price"
);

## Primary and Foreign Keys
### Primary Keys
Italicized

### Foreign Keys
**Connections**

Connections.UserId to Users.UserId

Connections.PlatformId to Platforms.PlatformId

**Orders**

Orders.OrderStatusId to OrderStatuses.OrderStatusId

Orders.ListingId to Listings.ListingId

Orders.UserId to Users.UserId

**ListingTypes**

ListingTypes.PlatformId to Platforms.PlatformId

**Listings**

Listings.PlatformId to Platforms.PlatformId

Listings.ListingTypeId to ListingTypes.ListingTypeId

Listings.UserId to Connections.UserId