# Goals
A plugin that takes care of the common hassles of creating a marketplace.

Idea: How can we avoid an implementation similar to Wordpress? This makes things slow, hard to trace errors, and migrations a pain. Maybe possible to investigate Meteor hot update feature combined with code generators. For example, normally we would make a generic model `Shop` and modify its visible name through a database lookup in a master constants table (eg `shop_name` => "Farm" or "Station" in DB). 
The alternative is, to have the variables physically replaced in the code in multiple places across the site (eg `shop_name` => "Farm" or "Station" in index.html and shops.html). In this scenario, making updates would be costly and slow but site performance should be faster. Also, better code tracking tools exist than do for database tracking.

If static value and logic must absolutely be maintained in DB, then separate DBs should be kept for logic (forms, etc) and for dynamic entries (form responses) to make migration easier.


## What do we mean by marketplace
Etsy, Airbnb, SpaceCadet

## Common issues
### Onboarding vendors (plugin - over API)
Vendors should be able to do it themselves but admins should also be able to help.

### API (core)
[DDP v REST](http://www.meteorpedia.com/read/REST_API#!)

### Vendor tools (plugin - over API)
Basic analysis for vendors

### Messaging (core)
Reminders, Late Fees, Questions, Etc

### Accepting payments (core)
Accepting payments is more than just connecting to the API. Need a checklist 

### Security (core)
Will vendors and customers trust you with user information.

### Cross platform (core) 
Should be available online, iPhone, and Android.

### Design (core)
- Images: Compressing. Maintaining aspect ratios.
- Theme support will is very important
- Modular design that can accommodate the layout of new plugins

### Superadmin (plugin - over API)
As the creator of the marketplace, you want to get an idea of whats going on at each vendor.

### Internationalization (plugin - probably related to design)

### Delivery & order tracking
