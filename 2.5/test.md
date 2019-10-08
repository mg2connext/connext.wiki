[connext](../globals.md) › ["clients/ClientsLayer"](../modules/_clients_clientslayer_.md) › [ClientsLayer](_clients_clientslayer_.clientslayer.md)

# Class: ClientsLayer

## Hierarchy

* [CommonLayer](_common_commonlayer_.commonlayer.md)

  ↳ **ClientsLayer**

## Implements

* [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)

## Index

### Constructors

* [constructor](_clients_clientslayer_.clientslayer.md#constructor)

### Properties

* [DisplayName](_clients_clientslayer_.clientslayer.md#displayname)
* [Logger](_clients_clientslayer_.clientslayer.md#logger)
* [Spinner](_clients_clientslayer_.clientslayer.md#spinner)
* [Storage](_clients_clientslayer_.clientslayer.md#storage)
* [USER_STATES](_clients_clientslayer_.clientslayer.md#user_states)

### Methods

* [CloseTemplates](_clients_clientslayer_.clientslayer.md#closetemplates)
* [DebugPanelClose](_clients_clientslayer_.clientslayer.md#debugpanelclose)
* [DebugPanelOpen](_clients_clientslayer_.clientslayer.md#debugpanelopen)
* [DebugPanelResetManualSet](_clients_clientslayer_.clientslayer.md#debugpanelresetmanualset)
* [GetABTestCookie](_clients_clientslayer_.clientslayer.md#getabtestcookie)
* [GetOptions](_clients_clientslayer_.clientslayer.md#getoptions)
* [GetVersion](_clients_clientslayer_.clientslayer.md#getversion)
* [GetVersionInfo](_clients_clientslayer_.clientslayer.md#getversioninfo)
* [IntegrateProduct](_clients_clientslayer_.clientslayer.md#integrateproduct)
* [Logout](_clients_clientslayer_.clientslayer.md#logout)
* [Run](_clients_clientslayer_.clientslayer.md#run)
* [SetABTestCookie](_clients_clientslayer_.clientslayer.md#setabtestcookie)
* [init](_clients_clientslayer_.clientslayer.md#init)

## Constructors

###  constructor

\+ **new ClientsLayer**(): *[ClientsLayer](_clients_clientslayer_.clientslayer.md)*

*Overrides [CommonLayer](_common_commonlayer_.commonlayer.md).[constructor](_common_commonlayer_.commonlayer.md#constructor)*

Defined in clients/ClientsLayer.ts:16

**Returns:** *[ClientsLayer](_clients_clientslayer_.clientslayer.md)*

## Properties

###  DisplayName

• **DisplayName**: *string* = "ConneXt"

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md).[DisplayName](../interfaces/_publicoptions_.publicoptions.md#displayname)*

*Overrides [CommonLayer](_common_commonlayer_.commonlayer.md).[DisplayName](_common_commonlayer_.commonlayer.md#displayname)*

Defined in clients/ClientsLayer.ts:16

___

###  Logger

• **Logger**: *object*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md).[Logger](../interfaces/_publicoptions_.publicoptions.md#logger)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[Logger](_common_commonlayer_.commonlayer.md#logger)*

Defined in common/CommonLayer.ts:17

#### Type declaration:

* **GetSessionLogs**(): *string[]*

* **StartTracing**(): *void*

* **StopTracing**(): *void*

___

###  Spinner

• **Spinner**: *object* =  function (element) {
        return {
            loaders: [],
            on: function (element) {
                let loader;
                // fix to jquery element
                if (element[0]) {
                    element = element[0];
                }

                loader = new Loader(element);
                this.loaders.push(loader);
                loader.on();

            },
            off: function () {
                this.loaders.forEach((loader) => {
                    loader.off();
                })
            }
        }
    }()

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md).[Spinner](../interfaces/_publicoptions_.publicoptions.md#spinner)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[Spinner](_common_commonlayer_.commonlayer.md#spinner)*

Defined in common/CommonLayer.ts:55

#### Type declaration:

* **loaders**: *undefined[]* =  []

* **off**(): *void*

* **on**(`element`: any): *void*

___

###  Storage

• **Storage**: *any*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md).[Storage](../interfaces/_publicoptions_.publicoptions.md#storage)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[Storage](_common_commonlayer_.commonlayer.md#storage)*

Defined in common/CommonLayer.ts:18

___

###  USER_STATES

• **USER_STATES**: *object* =  UserStates

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md).[USER_STATES](../interfaces/_publicoptions_.publicoptions.md#user_states)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[USER_STATES](_common_commonlayer_.commonlayer.md#user_states)*

Defined in common/CommonLayer.ts:19

#### Type declaration:

* **LoggedIn**: *string* = "Logged In"

* **NoActiveSubscription**: *string* = "No Active Subscription"

* **NotLoggedIn**: *string* = "Logged Out"

* **Subscribed**: *string* = "Subscribed"

* **SubscribedNotEntitled**: *string* = "Subscribed Not Entitled"

## Methods

###  CloseTemplates

▸ **CloseTemplates**(): *any*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[CloseTemplates](_common_commonlayer_.commonlayer.md#closetemplates)*

Defined in common/CommonLayer.ts:39

**Returns:** *any*

___

###  DebugPanelClose

▸ **DebugPanelClose**(): *void*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[DebugPanelClose](_common_commonlayer_.commonlayer.md#debugpanelclose)*

Defined in common/CommonLayer.ts:92

**Returns:** *void*

___

###  DebugPanelOpen

▸ **DebugPanelOpen**(): *void*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[DebugPanelOpen](_common_commonlayer_.commonlayer.md#debugpanelopen)*

Defined in common/CommonLayer.ts:88

**Returns:** *void*

___

###  DebugPanelResetManualSet

▸ **DebugPanelResetManualSet**(): *void*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[DebugPanelResetManualSet](_common_commonlayer_.commonlayer.md#debugpanelresetmanualset)*

Defined in common/CommonLayer.ts:96

**Returns:** *void*

___

###  GetABTestCookie

▸ **GetABTestCookie**(): *string*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[GetABTestCookie](_common_commonlayer_.commonlayer.md#getabtestcookie)*

Defined in common/CommonLayer.ts:80

**Returns:** *string*

___

###  GetOptions

▸ **GetOptions**(): *[OptionsPublicModel](_clients_models_optionspublicmodel_.optionspublicmodel.md)*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

Defined in clients/ClientsLayer.ts:36

**Returns:** *[OptionsPublicModel](_clients_models_optionspublicmodel_.optionspublicmodel.md)*

___

###  GetVersion

▸ **GetVersion**(): *string*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[GetVersion](_common_commonlayer_.commonlayer.md#getversion)*

Defined in common/CommonLayer.ts:43

**Returns:** *string*

___

###  GetVersionInfo

▸ **GetVersionInfo**(): *string*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[GetVersionInfo](_common_commonlayer_.commonlayer.md#getversioninfo)*

Defined in common/CommonLayer.ts:47

**Returns:** *string*

___

###  IntegrateProduct

▸ **IntegrateProduct**(): *void*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[IntegrateProduct](_common_commonlayer_.commonlayer.md#integrateproduct)*

Defined in common/CommonLayer.ts:51

**Returns:** *void*

___

###  Logout

▸ **Logout**(): *void*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[Logout](_common_commonlayer_.commonlayer.md#logout)*

Defined in common/CommonLayer.ts:35

**Returns:** *void*

___

###  Run

▸ **Run**(`runOptions?`: any): *void*

Defined in clients/ClientsLayer.ts:24

**Parameters:**

Name | Type |
------ | ------ |
`runOptions?` | any |

**Returns:** *void*

___

###  SetABTestCookie

▸ **SetABTestCookie**(`value`: any): *void*

*Inherited from [CommonLayer](_common_commonlayer_.commonlayer.md).[SetABTestCookie](_common_commonlayer_.commonlayer.md#setabtestcookie)*

Defined in common/CommonLayer.ts:84

**Parameters:**

Name | Type |
------ | ------ |
`value` | any |

**Returns:** *void*

___

###  init

▸ **init**(`options?`: any): *void*

*Implementation of [PublicOptions](../interfaces/_publicoptions_.publicoptions.md)*

Defined in clients/ClientsLayer.ts:31

**Parameters:**

Name | Type |
------ | ------ |
`options?` | any |

**Returns:** *void*