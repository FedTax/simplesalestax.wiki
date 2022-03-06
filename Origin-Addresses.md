To accurately calculate sales tax, Simple Sales Tax needs to know both the _Origin Address_ and the _Destination Address_ for all orders. These are the address the order is shipping from and the address the order is shipping to, respectively. This document explains how Origin Addresses are used and managed in Simple Sales Tax.

## Managing Origin Addresses

### Adding Origin Addresses

Simple Sales Tax allows you to set one or more of your TaxCloud [Locations](https://taxcloud.com/go/locations) as Origin Addresses that shipments will be sent from. You can select the Locations that will be used as Origin Addresses on the Simple Sales Tax settings page under WooCommerce > Settings > Integrations > Simple Sales Tax > Address Settings > Shipping Origin Addresses.

![Screenshot 2022-03-06 at 13-16-12 WooCommerce settings ‹ Simple Sales Tax — WordPress](https://user-images.githubusercontent.com/5545098/156936369-94b4769c-a633-4c8c-9be7-5fedc372ed5a.png)

By default, all addresses you select here will be considered as valid shipping origins for all of your products. If you have products that only ship from a subset of the configured shipping origins you will need to configure those as described below.

### Setting Origin Addresses for a Product

You may have products that only ship from a subset of the shipping origins configured on the Simple Sales Tax settings page. In these scenarios you'll need to override the default origin addresses for those products. To do so...

1. Edit the product
2. Scroll down to the Product data meta box and click the Shipping tab
3. Select the shipping origin(s) for the product under _Origin addresses_

![Screenshot 2022-03-06 at 13-26-56 Edit product “General Product” ‹ Simple Sales Tax — WordPress](https://user-images.githubusercontent.com/5545098/156936790-81fa3663-56fe-4a89-8973-b71ca934fe72.png)

## FAQ

### If a product has multiple Origin Addresses, which one does Simple Sales Tax use?

Simple Sales Tax will first look for an Origin Address in the customer's state. If one or more matching addresses are found, it will select the first one.

If there are no Origin Addresses in the customer's state, Simple Sales Tax will select the first address from all addresses configured for the product.

Developers can change the default behavior and implement more sophisticated logic for choosing the right origin address with the [wootax_origin_address](https://github.com/bporcelli/simplesalestax/wiki/Simple-Sales-Tax-Filters#wootax_origin_address) filter.

### My TaxCloud Location is not showing in the Origin Address list on the settings page. Help!

Simple Sales Tax loads the latest [Locations](https://taxcloud.com/go/locations) from your TaxCloud account when the plugin settings are saved. If you've recently made changes to the Locations in your account they may not appear immediately.

To get the latest changes to appear, try these steps:
1. Go to the Simple Sales Tax settings page under WooCommerce > Settings > Integrations > Simple Sales Tax.
1. Make sure you have valid API credentials entered in the TaxCloud Settings section.
1. Click the "Save changes" button (note: you may have to do this twice).

If you still need help after performing these steps please [contact support](https://taxcloud.net/support) for further assistance.

### Why does Simple Sales Tax need to know where my orders are shipping from?

TaxCloud requires an origin address to calculate sales tax because some states use the origin of the transaction to determine which tax rules apply for intrastate transactions. The TaxCloud [developer documentation](https://taxcloud.net/developer#what-is-an-address-object) explains it like so:

> TaxCloud requires **both** an _origin_ and _destination_ address for all Lookup API requests. We understand this may be inconvenient, but it is not our fault.
>
> In the US, all interstate (crossing state borders) commerce transactions enjoy consistent tax sourcing rules to the destination of the transaction (the buyer's shipping address, or billing address for digital goods)—this is called _destination sourcing_ in tax-geek circles. However, for intrastate (within a single state) transactions, a handful of states source the tax jurisdiction to the origin of the transaction—this is called _origin sourcing_ in tax-geek circles.