Razer Merchant Services Inpage Checkout Guide v1.0
=======================================

Important
--------------------
``
Please do not generate your vcode in JS as this will disclose the merchant verify key.
``

Getting started
---------------

**Register your domain by email to our support : [support-sa@razer.com](mailto:support-sa@razer.com)**

Include below javascript library in your web.

```html
 <!-- jQuery (necessary for MOLPay Seamless JavaScript plugins) -->
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
 <script src="https://www.onlinepayment.com.my/MOLPay/API/seamlessiframe/js/1.0/MOLPay_seamlessiframe.deco.js"></script> 
```

Example
---------

![Seamless Iframe Demo](http://www.molpay.com/seamlessiframe-demo/images/seamlessiframe-v1.0.png "Example Button")
```html
<!-- Radio button trigger MOLPay Seamless Iframe -->
<input type="radio" name="payment_options" id="paymentcredit_alb-paymex" value="credit" data-toggle="molpayseamlessiframe" data-mpsmerchantid="MOLPay_seamless_Dev" data-mpschannel="credit" data-mpsamount="1.20" data-mpsorderid="TEST1139669863" data-mpsbill_name="MOLPay Demo" data-mpsccbox="#MOLPAYCC" required />
```
```html
<!-- Div element for iframe to be loaded -->
<div id="MOLPAYCC"></div>
```
View our [demo](http://www.molpay.com/seamlessiframe-demo/1.0/index.php) or [download](http://www.molpay.com/seamlessiframe-demo/download/seamlessiframe-demo-v1.0.zip).

Usage
-----

The MOLPay seamless iframe plugin process your button, via data attributes.

<h3>Via data attributes</h3>

Activate a MOLPay seamless iframe without writing JavaScript. Set <code>data-toggle="molpayseamlessiframe"</code> on a controller element, like a radio button, along with a <code>data-mpsamount="1.01"</code> to set value.

```html
<input type="radio" data-toggle="molpayseamlessiframe">Pay by Credit/Debit Card</button> 
```

<h3>Options</h3>

Options can be passed via data attributes or JavaScript. For data attributes, append the option name to <code>data-</code>, as in <code>data-mpsamount=""</code>.

|Name | Data Type (size) | M/O | Description
--- | --- | --- | --- 
|mpsmerchantid |	an{1..32} |	*M*	| Merchant login username provided by MOLPay.
|mpschannel    |	an{3..32} |	*M* | Refer to **Appendix C** for more channel code.
|mpsamount |	ns{10,2} |	*M* |	The transaction amount in one bill. **Min accepted amount : 1.01**
|mpsorderid |	an{1..32} |	*M* |	Bill / Invoice no. provided by merchant.
|mpsbill_name |	a{1..128} |	*M* |	Buyer name.
|mpsbill_email |	ans{1..128} |	*M* |	Buyer email.
|mpsbill_mobile |	n{1..128} |	*M* |	Buyer mobile contact number.
|mpsbill_desc |	an{1..200} |	*M* |	Bill / Description provided by merchant / buyer.
|mpscountry |	a{2} |	*O* |	Buyer country.
|mpsvcode |	an{32} |	*C* | This is the data integrity protection hash string provided by merchant.
|mpscurrency |	a{3} |	*O* | Payment currency, E.g. MYR, SGD, USD & etc.
|mpslangcode |	a{2} |	*O* |	Default language, E.g. 'en' for default.
|mpsreturnurl |	ans{1..200} |	*O* |	Obsoleted. Used for multiple return URL. All URLs must be registered beforehand with MOLPay.
|mpstokenstatus | n[0/1] | *O* | To tokenized the transaction. |
|mpsccbox | ans |	*M* |	Element id or class name to show the iframe. E.g. #MOLPAYCC, .MOLPAYCC.

Appendix A: Data Type Details
--------------------------------
|No | Code | Description
----|------|----
|1. | a | Letters, A-Za-z
|2. | n | Numbers, 0-9
|3. | s | Symbols, .:|?*,!&_-
|4. | {x} | Fixed length x
|5. | {y..x} | Length range: y – x
|6. | {y,x} | Number range: 0-9. 0-9

Appendix B: M/O Details
--------------------------------
|No | Code | Description
----|------|----
|1. | M | Mandatory field.
|2. | O | Optional field, value can be empty.
|3. | C | Conditional

Appendix C: Channel details (mpschannel)
--------------------------------
|No | Code | Description| Type
----|------|-----|--------
|1. | credit | Credit Card/ Debit Card | Credit Card

Data attributes for individual Razer Merchant Services seamless iframe
----------------------------------------------
Options for individual MOLPay seamless iframe can alternatively be specified through the use of data attributes, as explained above.

Return Parameters
-----------------
- All return parameters are same as described in MOLPay API for merchant. 
- Merchant can use the same return URL script for this seamless iframe integration.
- Once payment done, existing page will be replaced by the merchant return URL.

Support
-------
Merchant Technical Support / Customer Care : [support-sa@razer.com](mailto:support-sa@razer.com) <br>
Sales/Reseller Enquiry : [sales-sa@razer.com](mailto:sales-sa@razer.com) <br>
Marketing Campaign : [marketing-sa@razer.com](mailto:marketing-sa@razer.com) <br>
Channel/Partner Enquiry : [channel-sa@razer.com](mailto:channel-sa@razer.com) <br>
Media Contact : [media-sa@razer.com](mailto:media-sa@razer.com) <br>
R&D and Tech-related Suggestion : [technical-sa@razer.com](mailto:technical-sa@razer.com) <br>
Abuse Reporting : [abuse-sa@razer.com](mailto:abuse-sa@razer.com)