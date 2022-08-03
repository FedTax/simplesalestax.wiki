Simple Sales Tax provides several filters for developers. Some of the most useful filters are documented below.

## wootax_product_price

Set the taxable price for a product.

### Example

```php
/**
 * Change the taxable price of the product with ID 1234 to 0.
 *
 * @param float      $price   Taxable product price.
 * @param WC_Product $product Product object.
 *
 * @return float New taxable product price.
 */
function sst_change_taxable_product_price( $price, $product ) {
    if ( 1234 === $product->get_id() ) {
        $price = 0;
    }

    return $price;
}

add_filter( 'wootax_product_price', 'sst_change_taxable_product_price', 10, 2 );
```

## wootax_shipping_price

Set the taxable price for a shipping rate.

### Example

```php
/**
 * Change the taxable price of the `flat_rate` shipping method to 0.
 *
 * @param float            $price         Taxable shipping amount.
 * @param WC_Shipping_Rate $shipping_rate Shipping rate object.
 *
 * @return float New taxable shipping price.
 */
function sst_change_taxable_shipping_price( $price, $shipping_rate ) {
    if ( 'flat_rate' === $shipping_rate->get_method_id() ) {
        $price = 0;
    }

    return $price;
}

add_filter( 'wootax_shipping_price', 'sst_change_taxable_shipping_price', 10, 2 );
```

## wootax_fee_price

Set the taxable price for a fee.

### Example

```php
/**
 * Change the taxable price of a WooCommerce fee with the id 'my-fee' to 0.
 *
 * @param float  $price Taxable fee price.
 * @param object $fee   An object with details about the fee. Will include `id` and `amount` keys.
 *
 * @return float New taxable fee price.
 */
function sst_change_taxable_fee_price( $price, $fee ) {
    if ( 'my-fee' === $fee->id ) {
        $price = 0;
    }

    return $price;
}

add_filter( 'wootax_fee_price', 'sst_change_taxable_fee_price', 10, 2 );
```

## wootax_product_tic

Dynamically change the Taxability Information Code (TIC) for a product. A full list of available TICs can be found [here](https://taxcloud.com/tic).

### Example

```php
/**
 * Change the TIC for variation 3456 of product 1234 to "Lumber" (94002).
 *
 * @param string $tic          Product Taxability Information Code (TIC).
 * @param int    $product_id   The product ID.
 * @param int    $variation_id Variation ID if product is variation.
 *
 * @return string New product TIC.
 */
function sst_change_tic_for_product_variation( $tice, $product_id, $variation_id = 0 ) {
    if ( 1234 === $product_id && 3456 === $variation_id ) {
        $tic = '94002';
    }

    return $tic;
}

add_filter( 'wootax_product_tic', 'sst_change_tic_for_product_variation', 10, 3 );
```

## sst_shipping_tic

Set the Taxability Information Code (TIC) used for shipping charges. By default the TIC selected on the plugin settings page under Advanced Settings is used.

### Example

```php
/**
 * Change the default TIC for shipping charges. 
 *
 * @param string $shipping_tic TIC for shipping charges.
 * @param string $method_id    Shipping method ID.
 *
 * @return string New TIC for shipping charges.
 */
function sst_change_shipping_tic( $shipping_tic, $method_id ) {
    if ( 'flat_rate' === $method_id ) {
        // 11000 - "Handling, crating, packing, preparation for mailing or delivery, and similar charges".   
        return '11000';
    } else if ( 'usps' === $method_id ) {
        // 11011 - "Transportation, shipping, postage, and similar charges by USPS".
        return '11011';
    }

    // Use default from plugin settings.
    return $shipping_tic;
}

add_filter( 'sst_shipping_tic', 'sst_change_shipping_tic', 10, 2 );
```

> **Note:** `sst_shipping_tic` replaces `wootax_shipping_tic`, which was deprecated in Simple Sales Tax 7.0.

## wootax_fee_tic

Set the Taxability Information Code (TIC) used for fees. By default the TIC 10010 (Charges by the seller for any services necessary to complete the sale (other than delivery or installation)) is used.

### Example

```php
/**
 * Change the TIC for fees to "Charges by the seller for any services
 * necessary to complete the sale (other than delivery)" (10040).
 *
 * @param string $fee_tic TIC used for fees.
 *
 * @return string New TIC for fees.
 */
function sst_change_fee_tic( $fee_tic ) {
    return '10040';
}

add_filter( 'wootax_fee_tic', 'sst_change_fee_tic' );
```

## wootax_sign_up_fee_tic

Set the Taxability Information Code (TIC) for subscription sign up fees. By default the TIC 91070 (Membership fees) is used.

```php
/**
 * Change the TIC for WooCommerce Subscriptions sign up fees to
 * "Health Club Membership Fees" (91072).
 *
 * @param string $fee_tic TIC used for fees.
 *
 * @return string New TIC for fees.
 */
function sst_change_sign_up_fee_tic( $fee_tic ) {
    return '91072';
}

add_filter( 'wootax_sign_up_fee_tic', 'sst_change_sign_up_fee_tic' );
```

## wootax_origin_address

Set the origin address for a product. The origin address is the address from which the product is shipped.

### Example

```php
/**
 * Change the origin address of a product.
 *
 * @param $origin_address SST_Origin_Address Origin address for a product.
 * @param $item           array              Associative array with keys `product_id`, `variation_id`,
 *                                           `quantity`, and `data`. A `WC_Product` object is saved
 *                                           under `data`.
 * @param $destination    TaxCloud\Address   Destination address for product.
 *
 * @return SST_Origin_Address New origin address for product.
 */
function sst_change_product_origin_address( $origin_address, $item, $destination ) {
    $product = $item['data'];
    
    if ( 1234 === $product->get_id() ) {
        $origin_address = new SST_Origin_Address(
             'my-address',
             false,
             '123 Easy Street',
             'Apt A',
             'Beverly Hills',
             'CA',
             '90210'
        );
    }

    return $origin_address;
}

add_filter( 'wootax_origin_address', 'sst_change_product_origin_address', 10, 3 );
```

## wootax_pickup_address

Set the address used for tax calculations for local pickup orders. By default, the first address in the Shipping Origin Addresses field on the Simple Sales Tax settings page is used.

```php
/**
 * Change the destination address used when calculating tax for local pickup orders.
 *
 * @param $pickup_address SST_Origin_Address Address used to determine tax for local pickup orders.
 * @param $order          WC_Order           Order object. NULL when calculating tax during checkout.
 *
 * @return SST_Origin_Address New pickup address.
 */
function sst_change_local_pickup_address( $pickup_address, $order = null ) {
    if ( $order && 'yes' === $order->get_meta( 'use_custom_pickup_address' ) ) {
        $pickup_address = new SST_Origin_Address(
             'my-address',
             false,
             '123 Easy Street',
             'Apt A',
             'Beverly Hills',
             'CA',
             '90210'
        );
    }

    return $pickup_address;
}

add_filter( 'wootax_pickup_address', 'sst_change_local_pickup_address', 10, 2 );
```

## wootax_local_delivery_methods

Set the list of shipping methods considered to be "local delivery" methods by Simple Sales Tax. By default `local_delivery` and `legacy_local_delivery` are included.

```php
/**
 * Adds the `my_delivery` method to the list of local delivery shipping methods
 * for Simple Sales Tax.
 *
 * @param array $method_ids List of IDs of local delivery shipping methods.
 *
 * @return array Updated list of local delivery shipping methods.
 */
function sst_add_my_delivery_to_local_delivery_methods( $method_ids ) {
    $method_ids[] = 'my_delivery';
    return $method_ids;
}

add_filter( 'wootax_local_delivery_methods', 'sst_add_my_delivery_to_local_delivery_methods' );
```

## wootax_rate_label

Set the label for the Simple Sales Tax tax rate. By default it is "Sales Tax".

```php
/**
 * Change the label for the Simple Sales Tax tax rate to "Tax".
 *
 * @param string $label Label for the SST tax rate.
 *
 * @return string New label for SST tax rate.
 */
function sst_change_tax_rate_label( $label ) {
    return __( 'Tax', 'my-plugin' );
}

add_filter( 'wootax_rate_label', 'sst_change_tax_rate_label' );
```