# OrderInvoiceAdd

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orderId** | **String** | Defines the order to invoice | [optional] 
**storeId** | **String** | Defines the store of the order. The store of the order is taken when not specified | [optional] 
**items** | [OrderInvoiceAddItemsInner] | Defines the items of the order to invoice and their quantities. Everything not invoiced yet is invoiced when not specified | [optional] 
**comment** | **String** | Defines the comment of the invoice | [optional] 
**sendNotifications** | **Bool** | Send the invoice to the customer by email | [optional] [default to false]
**isOnline** | **Bool** | Defines whether the invoice captures the payment online, through the payment method, when the method supports it. The payment is captured offline when false | [optional] [default to true]
**orderStatus** | **String** | Defines the order status that creates the invoice. Only a status that creates an invoice is accepted. The status of an accepted payment is taken when not specified | [optional] 
**shipmentId** | **String** | Defines the shipment of the order the document is for. Required when the order was shipped in several shipments | [optional] 
**number** | **String** | Defines the number of the invoice or credit note as printed on the document | [optional] 
**documentType** | **String** | Defines whether the document is an invoice or a credit note for a refund or return | [optional] [default to "invoice"]
**transactionId** | **String** | Defines the refund or return transaction the credit note is issued for. Required when document_type is credit_note | [optional] 
**totalPrice** | **Double** | Defines the total amount of the document, VAT included. When specified, it must match the total the store calculated for the order or shipment. For sellers with VAT Calculation Service Option 2 Amazon requires both total_price and tax_price, otherwise it rejects the feed after processing | [optional] 
**taxPrice** | **Double** | Defines the total VAT amount of the document. When specified, it must match the VAT the store calculated for the order or shipment. For sellers with VAT Calculation Service Option 2 Amazon requires both total_price and tax_price, otherwise it rejects the feed after processing | [optional] 
**url** | **String** | Defines the public URL of the PDF document. Required if content is not specified | [optional] 
**content** | **String** | Defines the PDF document encoded in base64. Required if url is not specified | [optional] 
**idempotencyKey** | **String** | A unique identifier associated with a specific request. Repeated requests with the same &lt;strong&gt;idempotency_key&lt;/strong&gt; return a cached response without re-executing the business logic. &lt;strong&gt;Please note that the cache lifetime is 15 minutes.&lt;/strong&gt; | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


