# LazyPaymentInitRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Merchant** | **string** |  | 
**Amount** | **int64** |  | 
**CallbackUrl** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**OrderId** | Pointer to **string** |  | [optional] 
**Mobile** | Pointer to **string** |  | [optional] 
**AllowedCards** | Pointer to **[]string** |  | [optional] 
**LedgerId** | Pointer to **string** |  | [optional] 
**NationalCode** | Pointer to **string** |  | [optional] 
**CheckMobileWithCard** | Pointer to **bool** |  | [optional] 

## Methods

### NewLazyPaymentInitRequest

`func NewLazyPaymentInitRequest(merchant string, amount int64, callbackUrl string, ) *LazyPaymentInitRequest`

NewLazyPaymentInitRequest instantiates a new LazyPaymentInitRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLazyPaymentInitRequestWithDefaults

`func NewLazyPaymentInitRequestWithDefaults() *LazyPaymentInitRequest`

NewLazyPaymentInitRequestWithDefaults instantiates a new LazyPaymentInitRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMerchant

`func (o *LazyPaymentInitRequest) GetMerchant() string`

GetMerchant returns the Merchant field if non-nil, zero value otherwise.

### GetMerchantOk

`func (o *LazyPaymentInitRequest) GetMerchantOk() (*string, bool)`

GetMerchantOk returns a tuple with the Merchant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerchant

`func (o *LazyPaymentInitRequest) SetMerchant(v string)`

SetMerchant sets Merchant field to given value.


### GetAmount

`func (o *LazyPaymentInitRequest) GetAmount() int64`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *LazyPaymentInitRequest) GetAmountOk() (*int64, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *LazyPaymentInitRequest) SetAmount(v int64)`

SetAmount sets Amount field to given value.


### GetCallbackUrl

`func (o *LazyPaymentInitRequest) GetCallbackUrl() string`

GetCallbackUrl returns the CallbackUrl field if non-nil, zero value otherwise.

### GetCallbackUrlOk

`func (o *LazyPaymentInitRequest) GetCallbackUrlOk() (*string, bool)`

GetCallbackUrlOk returns a tuple with the CallbackUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackUrl

`func (o *LazyPaymentInitRequest) SetCallbackUrl(v string)`

SetCallbackUrl sets CallbackUrl field to given value.


### GetDescription

`func (o *LazyPaymentInitRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LazyPaymentInitRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LazyPaymentInitRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LazyPaymentInitRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetOrderId

`func (o *LazyPaymentInitRequest) GetOrderId() string`

GetOrderId returns the OrderId field if non-nil, zero value otherwise.

### GetOrderIdOk

`func (o *LazyPaymentInitRequest) GetOrderIdOk() (*string, bool)`

GetOrderIdOk returns a tuple with the OrderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrderId

`func (o *LazyPaymentInitRequest) SetOrderId(v string)`

SetOrderId sets OrderId field to given value.

### HasOrderId

`func (o *LazyPaymentInitRequest) HasOrderId() bool`

HasOrderId returns a boolean if a field has been set.

### GetMobile

`func (o *LazyPaymentInitRequest) GetMobile() string`

GetMobile returns the Mobile field if non-nil, zero value otherwise.

### GetMobileOk

`func (o *LazyPaymentInitRequest) GetMobileOk() (*string, bool)`

GetMobileOk returns a tuple with the Mobile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMobile

`func (o *LazyPaymentInitRequest) SetMobile(v string)`

SetMobile sets Mobile field to given value.

### HasMobile

`func (o *LazyPaymentInitRequest) HasMobile() bool`

HasMobile returns a boolean if a field has been set.

### GetAllowedCards

`func (o *LazyPaymentInitRequest) GetAllowedCards() []string`

GetAllowedCards returns the AllowedCards field if non-nil, zero value otherwise.

### GetAllowedCardsOk

`func (o *LazyPaymentInitRequest) GetAllowedCardsOk() (*[]string, bool)`

GetAllowedCardsOk returns a tuple with the AllowedCards field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowedCards

`func (o *LazyPaymentInitRequest) SetAllowedCards(v []string)`

SetAllowedCards sets AllowedCards field to given value.

### HasAllowedCards

`func (o *LazyPaymentInitRequest) HasAllowedCards() bool`

HasAllowedCards returns a boolean if a field has been set.

### GetLedgerId

`func (o *LazyPaymentInitRequest) GetLedgerId() string`

GetLedgerId returns the LedgerId field if non-nil, zero value otherwise.

### GetLedgerIdOk

`func (o *LazyPaymentInitRequest) GetLedgerIdOk() (*string, bool)`

GetLedgerIdOk returns a tuple with the LedgerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLedgerId

`func (o *LazyPaymentInitRequest) SetLedgerId(v string)`

SetLedgerId sets LedgerId field to given value.

### HasLedgerId

`func (o *LazyPaymentInitRequest) HasLedgerId() bool`

HasLedgerId returns a boolean if a field has been set.

### GetNationalCode

`func (o *LazyPaymentInitRequest) GetNationalCode() string`

GetNationalCode returns the NationalCode field if non-nil, zero value otherwise.

### GetNationalCodeOk

`func (o *LazyPaymentInitRequest) GetNationalCodeOk() (*string, bool)`

GetNationalCodeOk returns a tuple with the NationalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNationalCode

`func (o *LazyPaymentInitRequest) SetNationalCode(v string)`

SetNationalCode sets NationalCode field to given value.

### HasNationalCode

`func (o *LazyPaymentInitRequest) HasNationalCode() bool`

HasNationalCode returns a boolean if a field has been set.

### GetCheckMobileWithCard

`func (o *LazyPaymentInitRequest) GetCheckMobileWithCard() bool`

GetCheckMobileWithCard returns the CheckMobileWithCard field if non-nil, zero value otherwise.

### GetCheckMobileWithCardOk

`func (o *LazyPaymentInitRequest) GetCheckMobileWithCardOk() (*bool, bool)`

GetCheckMobileWithCardOk returns a tuple with the CheckMobileWithCard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckMobileWithCard

`func (o *LazyPaymentInitRequest) SetCheckMobileWithCard(v bool)`

SetCheckMobileWithCard sets CheckMobileWithCard field to given value.

### HasCheckMobileWithCard

`func (o *LazyPaymentInitRequest) HasCheckMobileWithCard() bool`

HasCheckMobileWithCard returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


