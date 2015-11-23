# OVERVIEW
A platform in which to easily create and maintain different ecommerce markets and storefronts.

# GOALS
* Open source production of the platform (if someone wants to run an instance of Mart then they can do so)
* Allow users to easily create and maintain their own specific ecommerce market
* Allow users to easily create and maintain their own specific ecommerce storefronts in which to sell their products
* Storefronts will be categorized into different markets by the users who own them
* Allow users to customize their markets and storefronts with CSS, SCSS, or LESS
* Handle all things related to the transfer of payments

# SPECIFICATIONS
The platform is to be built in Meteor to allow for quick prototyping and easy handling of the full stack. Most, if not all, components of the platform can be generic and allow for users to customize the look and feel of their markets using custom CSS (like reddit’s subreddit CSS themes). With this customization a component must be built to handle the processing of custom CSS and preventing users from entering any CSS that may be malicious.