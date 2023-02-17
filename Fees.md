The **Bridge.sol** contract is in charge of gathering fees for every new deposit made. To accomplish this, it calls a fee handler that can be specified by calling the [`adminChangeFeeHandler`](https://github.com/sygmaprotocol/sygma-solidity/blob/92e2d4d52754cbbf510f247cacf09ad3f71aa469/contracts/Bridge.sol#L202) method. As long as the fee handler follows the [`IFeeHandler`](https://github.com/sygmaprotocol/sygma-solidity/blob/master/contracts/interfaces/IFeeHandler.sol) interface, different implementations can be utilized.

In all Sygma environments, the `IFeeHandler` implementation being used is the [`FeeHandlerRouter`](https://github.com/sygmaprotocol/sygma-solidity/blob/master/contracts/handlers/FeeHandlerRouter.sol). This particular implementation allows a more granular control of handling fees, based on the resourceID and destination domainID.

#### FeeHandlerRouter

#### BasicFeeHandler

#### FeeHandlerWithOracle