# Handling fees

The **Bridge.sol** contract is responsible for collecting fees on every new deposit made. To achieve this, it calls a fee handler that can be specified using the [`adminChangeFeeHandler`](https://github.com/sygmaprotocol/sygma-solidity/blob/92e2d4d52754cbbf510f247cacf09ad3f71aa469/contracts/Bridge.sol#L202) method. As long as the fee handler follows the [`IFeeHandler`](https://github.com/sygmaprotocol/sygma-solidity/blob/master/contracts/interfaces/IFeeHandler.sol) interface, different implementations can be utilized.

> In all Sygma environments, the `IFeeHandler` implementation used is the [`FeeHandlerRouter`](https://github.com/sygmaprotocol/sygma-solidity/blob/master/contracts/handlers/FeeHandlerRouter.sol). This particular implementation allows for more granular control of handling fees based on the resourceID and destination domainID.


#### IFeeHandler
The IFeeHandler interface outlines the events and function signatures required by any fee handler implementation. The following are the mandatory function signatures:

- `collectFee(...)` - This function collects the fee based on the parameters provided and is called on every deposit request.
- `calculateFee(...)` - This function calculates the final fee amount based on the given parameters. It returns the final fee amount as a uint256 and the address of the token in which the fee is being paid as an address.

##### FeeCollected event

The fee handler implementation should emit the `FeeCollected` event every time the fee is successfully collected on the source chain. The `tokenAddress` parameter represents the token address in which the fee was collected, with `0` representing the base currency.

```solidity
event FeeCollected(
    address sender,
    uint8 fromDomainID,
    uint8 destinationDomainID,
    bytes32 resourceID,
    uint256 fee,
    address tokenAddress
);
```

##### FeeDistributed event

Fee handlers may implement the logic for distributing the collected fees. This logic should emit the `FeeDistributed` event for each address that receives a share of the fees.

```solidity
event FeeDistributed(
    address tokenAddress,
    address recipient,
    uint256 amount
);
```