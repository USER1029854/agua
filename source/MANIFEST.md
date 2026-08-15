# Verified source manifest — OpportunityOVault (Agua)

Full verified source is embedded in the Etherscan standard-json input for
`0xa98b4a70e17e55045cde4972b95bc2e8cec22a0f` (Ethereum) and is **byte-identical** for the
Monad peer `0x2abc42250154752273a4560e875c858623f83ecc`.

- Compiler: v0.8.24+commit.e11b9ed9 | optimizer runs=1 | viaIR | EVM=cancun
- Files: 55 (1 custom target + OpenZeppelin v4.9.x + LayerZero V2)

The only **custom / project** file is `src/OpportunityOVault.sol` (included at
`source/ethereum/OpportunityOVault.sol`). Everything else is standard OpenZeppelin /
LayerZero library code (verified as part of the deployed bytecode). A byte-for-byte diff of
each library file against its upstream tag was NOT performed — see report/03_UNRESOLVED_GAPS.md.

| bytes | path | origin |
|---:|---|---|
| 35081 | `lib/openzeppelin-contracts/contracts/utils/math/SafeCast.sol` | OpenZeppelin v4.9.x |
| 33132 | `src/OpportunityOVault.sol` | **CUSTOM (project)** |
| 19438 | `lib/solidity-bytes-utils/contracts/BytesLib.sol` | solidity-bytes-utils |
| 18999 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oft/OFTCore.sol` | LayerZero V2 |
| 12845 | `lib/openzeppelin-contracts/contracts/token/ERC20/ERC20.sol` | OpenZeppelin v4.9.x |
| 12781 | `lib/openzeppelin-contracts/contracts/utils/math/Math.sol` | OpenZeppelin v4.9.x |
| 12148 | `lib/openzeppelin-contracts/contracts/interfaces/IERC4626.sol` | OpenZeppelin v4.9.x |
| 9364 | `lib/openzeppelin-contracts/contracts/utils/Address.sol` | OpenZeppelin v4.9.x |
| 8406 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/libs/OptionsBuilder.sol` | LayerZero V2 |
| 8228 | `lib/openzeppelin-contracts/contracts/access/AccessControl.sol` | OpenZeppelin v4.9.x |
| 7321 | `lib/LayerZero-v2/packages/layerzero-v2/evm/messagelib/contracts/uln/libs/DVNOptions.sol` | LayerZero V2 |
| 6936 | `lib/openzeppelin-contracts/contracts/token/ERC20/utils/SafeERC20.sol` | OpenZeppelin v4.9.x |
| 6161 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oft/interfaces/IOFT.sol` | LayerZero V2 |
| 5631 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/OAppSender.sol` | LayerZero V2 |
| 5410 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/OAppReceiver.sol` | LayerZero V2 |
| 5355 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/precrime/OAppPreCrimeSimulator.sol` | LayerZero V2 |
| 4898 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/libs/OAppOptionsType3.sol` | LayerZero V2 |
| 3802 | `lib/openzeppelin-contracts/contracts/token/ERC20/extensions/IERC20Permit.sol` | OpenZeppelin v4.9.x |
| 3666 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/messagelib/libs/PacketV1Codec.sol` | LayerZero V2 |
| 3561 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/messagelib/libs/ExecutorOptions.sol` | LayerZero V2 |
| 3404 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oft/OFT.sol` | LayerZero V2 |
| 3360 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/OAppCore.sol` | LayerZero V2 |
| 3127 | `lib/openzeppelin-contracts/contracts/security/ReentrancyGuard.sol` | OpenZeppelin v4.9.x |
| 2993 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oft/libs/OFTComposeMsgCodec.sol` | LayerZero V2 |
| 2920 | `lib/openzeppelin-contracts/contracts/access/IAccessControl.sol` | OpenZeppelin v4.9.x |
| 2906 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oft/libs/OFTMsgCodec.sol` | LayerZero V2 |
| 2780 | `lib/openzeppelin-contracts/contracts/utils/Strings.sol` | OpenZeppelin v4.9.x |
| 2756 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/IMessageLibManager.sol` | LayerZero V2 |
| 2737 | `lib/openzeppelin-contracts/contracts/token/ERC20/IERC20.sol` | OpenZeppelin v4.9.x |
| 2616 | `lib/openzeppelin-contracts/contracts/access/Ownable.sol` | OpenZeppelin v4.9.x |
| 2593 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/ILayerZeroEndpointV2.sol` | LayerZero V2 |
| 2470 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/precrime/libs/Packet.sol` | LayerZero V2 |
| 1920 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/precrime/interfaces/IOAppPreCrimeSimulator.sol` | LayerZero V2 |
| 1864 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/interfaces/IOAppCore.sol` | LayerZero V2 |
| 1783 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/libs/CalldataBytesLib.sol` | LayerZero V2 |
| 1541 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/IMessagingChannel.sol` | LayerZero V2 |
| 1525 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/OApp.sol` | LayerZero V2 |
| 1466 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/libs/AddressCast.sol` | LayerZero V2 |
| 1442 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/interfaces/IOAppOptionsType3.sol` | LayerZero V2 |
| 1263 | `lib/openzeppelin-contracts/contracts/utils/math/SignedMath.sol` | OpenZeppelin v4.9.x |
| 1105 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/precrime/interfaces/IPreCrime.sol` | LayerZero V2 |
| 1076 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/interfaces/IOAppReceiver.sol` | LayerZero V2 |
| 1026 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/IMessagingComposer.sol` | LayerZero V2 |
| 987 | `lib/openzeppelin-contracts/contracts/utils/introspection/ERC165.sol` | OpenZeppelin v4.9.x |
| 962 | `lib/openzeppelin-contracts/contracts/utils/Context.sol` | OpenZeppelin v4.9.x |
| 923 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/ISendLib.sol` | LayerZero V2 |
| 909 | `lib/LayerZero-v2/packages/layerzero-v2/evm/oapp/contracts/oapp/interfaces/IOAppMsgInspector.sol` | LayerZero V2 |
| 853 | `lib/openzeppelin-contracts/contracts/utils/introspection/IERC165.sol` | OpenZeppelin v4.9.x |
| 805 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/IMessageLib.sol` | LayerZero V2 |
| 751 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/messagelib/libs/BitMaps.sol` | LayerZero V2 |
| 683 | `lib/openzeppelin-contracts/contracts/token/ERC20/extensions/IERC20Metadata.sol` | OpenZeppelin v4.9.x |
| 519 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/ILayerZeroReceiver.sol` | LayerZero V2 |
| 239 | `lib/LayerZero-v2/packages/layerzero-v2/evm/protocol/contracts/interfaces/IMessagingContext.sol` | LayerZero V2 |
| 178 | `lib/openzeppelin-contracts/contracts/interfaces/IERC20Metadata.sol` | OpenZeppelin v4.9.x |
| 151 | `lib/openzeppelin-contracts/contracts/interfaces/IERC20.sol` | OpenZeppelin v4.9.x |