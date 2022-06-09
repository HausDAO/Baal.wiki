This content has been moved to [Slither Baal Checklist](https://github.com/HausDAO/daohaus-monorepo/wiki/Slither-Baal-Checklist). Additional changes should be made to that document

Summary
 - [arbitrary-send](#arbitrary-send) (1 results) (High)
 - [name-reused](#name-reused) (4 results) (High)
 - [shadowing-state](#shadowing-state) (5 results) (High)
 - [incorrect-equality](#incorrect-equality) (4 results) (Medium)
 - [locked-ether](#locked-ether) (4 results) (Medium)
 - [reentrancy-no-eth](#reentrancy-no-eth) (1 results) (Medium)
 - [uninitialized-local](#uninitialized-local) (4 results) (Medium)
 - [unused-return](#unused-return) (1 results) (Medium)
 - [missing-zero-check](#missing-zero-check) (10 results) (Low)
 - [calls-loop](#calls-loop) (7 results) (Low)
 - [variable-scope](#variable-scope) (1 results) (Low)
 - [reentrancy-benign](#reentrancy-benign) (7 results) (Low)
 - [reentrancy-events](#reentrancy-events) (11 results) (Low)
 - [timestamp](#timestamp) (10 results) (Low)
 - [assembly](#assembly) (25 results) (Informational)
 - [pragma](#pragma) (1 results) (Informational)
 - [dead-code](#dead-code) (1 results) (Informational)
 - [solc-version](#solc-version) (58 results) (Informational)
 - [low-level-calls](#low-level-calls) (12 results) (Informational)
 - [missing-inheritance](#missing-inheritance) (1 results) (Informational)
 - [naming-convention](#naming-convention) (48 results) (Informational)
 - [redundant-statements](#redundant-statements) (2 results) (Informational)
 - [reentrancy-unlimited-gas](#reentrancy-unlimited-gas) (2 results) (Informational)
 - [too-many-digits](#too-many-digits) (4 results) (Informational)
 - [unimplemented-functions](#unimplemented-functions) (2 results) (Informational)
 - [unused-state](#unused-state) (12 results) (Informational)
 - [constable-states](#constable-states) (9 results) (Optimization)
 - [external-function](#external-function) (45 results) (Optimization)
## arbitrary-send
Impact: High
Confidence: Medium
 - [ ] ID-0
[GnosisSafe.handlePayment(uint256,uint256,uint256,address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L196-L213) sends eth to arbitrary user
	Dangerous calls:
	- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L196-L213


## name-reused
Impact: High
Confidence: High
 - [ ] ID-1
IERC165 is re-used:
	- [IERC165](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L5-L15)
	- [IERC165](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L15-L25)

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L5-L15


 - [ ] ID-2
Initializable is re-used:
	- [Initializable](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L35-L80)
	- [Initializable](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L35-L80)

./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L35-L80


 - [ ] ID-3
IBaal is re-used:
	- [IBaal](./contracts/LootERC20.sol#L9-L11)
	- [IBaal](./contracts/SharesERC20.sol#L12-L14)

./contracts/LootERC20.sol#L9-L11


 - [ ] ID-4
IERC20 is re-used:
	- [IERC20](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L9-L82)
	- [IERC20](./contracts/tools/TributeMinion.sol#L7-L9)

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L9-L82


## shadowing-state
Impact: High
Confidence: High
 - [ ] ID-5
[OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87) shadows:
	- [ContextUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87


 - [ ] ID-6
[Loot._name](./contracts/LootERC20.sol#L19) shadows:
	- [ERC20._name](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L42)

./contracts/LootERC20.sol#L19


 - [ ] ID-7
[Loot._symbol](./contracts/LootERC20.sol#L20) shadows:
	- [ERC20._symbol](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L43)

./contracts/LootERC20.sol#L20


 - [ ] ID-8
[Shares._name](./contracts/SharesERC20.sol#L28) shadows:
	- [ERC20._name](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L42)

./contracts/SharesERC20.sol#L28


 - [ ] ID-9
[Shares._symbol](./contracts/SharesERC20.sol#L29) shadows:
	- [ERC20._symbol](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L43)

./contracts/SharesERC20.sol#L29


## incorrect-equality
Impact: Medium
Confidence: High
 - [ ] ID-10
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L941-L974) uses a dangerous strict equality:
	- [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L968)

./contracts/Baal.sol#L941-L974


 - [ ] ID-11
[Baal.state(uint32)](./contracts/Baal.sol#L877-L911) uses a dangerous strict equality:
	- [prop.id == 0](./contracts/Baal.sol#L879)

./contracts/Baal.sol#L877-L911


 - [ ] ID-12
[Baal.state(uint32)](./contracts/Baal.sol#L877-L911) uses a dangerous strict equality:
	- [prop.votingStarts == 0](./contracts/Baal.sol#L887)

./contracts/Baal.sol#L877-L911


 - [ ] ID-13
[Shares._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/SharesERC20.sol#L323-L348) uses a dangerous strict equality:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/SharesERC20.sol#L333-L335)

./contracts/SharesERC20.sol#L323-L348


## locked-ether
Impact: Medium
Confidence: High
 - [ ] ID-14
Contract locking ether found:
	Contract [MultiSend](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66) has payable functions:
	 - [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66


 - [ ] ID-15
Contract locking ether found:
	Contract [GnosisSafeProxy](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44) has payable functions:
	 - [GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44


 - [ ] ID-16
Contract locking ether found:
	Contract [ShamanMinter](./contracts/tools/ShamanMinter.sol#L5-L21) has payable functions:
	 - [ShamanMinter.doubler(address[])](./contracts/tools/ShamanMinter.sol#L14-L20)
	But does not have a function to withdraw the ether

./contracts/tools/ShamanMinter.sol#L5-L21


 - [ ] ID-17
Contract locking ether found:
	Contract [RageQuitBank](./contracts/tools/RageQuitBank.sol#L4-L18) has payable functions:
	 - [RageQuitBank.memberAction(address,uint96,uint96)](./contracts/tools/RageQuitBank.sol#L13-L17)
	But does not have a function to withdraw the ether

./contracts/tools/RageQuitBank.sol#L4-L18


## reentrancy-no-eth
Impact: Medium
Confidence: Medium
 - [ ] ID-18
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L511-L569):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L562)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),address(0))](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [prop.status[3] = true](./contracts/Baal.sol#L564)

./contracts/Baal.sol#L511-L569


## uninitialized-local
Impact: Medium
Confidence: Medium
 - [ ] ID-19
[Baal._ragequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L666) is a local variable never initialized

./contracts/Baal.sol#L666


 - [ ] ID-20
[Baal.setShamans(address[],uint256[]).i](./contracts/Baal.sol#L695) is a local variable never initialized

./contracts/Baal.sol#L695


 - [ ] ID-21
[Baal.ragequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L633) is a local variable never initialized

./contracts/Baal.sol#L633


 - [ ] ID-22
[ShamanMinter.doubler(address[]).amounts](./contracts/tools/ShamanMinter.sol#L15) is a local variable never initialized

./contracts/tools/ShamanMinter.sol#L15


## unused-return
Impact: Medium
Confidence: Medium
 - [ ] ID-23
[TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123) ignores return value by [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)

./contracts/tools/TributeMinion.sol#L96-L123


## missing-zero-check
Impact: Low
Confidence: Medium
 - [ ] ID-24
[Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) lacks a zero-check on :
		- [avatar = _avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L25)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-25
[Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) lacks a zero-check on :
		- [target = _target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L33)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-26
[Baal.setUp(bytes)._avatar](./contracts/Baal.sol#L276) lacks a zero-check on :
		- [avatar = _avatar](./contracts/Baal.sol#L287)
		- [target = _avatar](./contracts/Baal.sol#L288)

./contracts/Baal.sol#L276


 - [ ] ID-27
[Baal.setUp(bytes)._multisendLibrary](./contracts/Baal.sol#L275) lacks a zero-check on :
		- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L299)

./contracts/Baal.sol#L275


 - [ ] ID-28
[Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L610) lacks a zero-check on :
		- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L614)

./contracts/Baal.sol#L610


 - [ ] ID-29
[BaalSummoner.constructor(address,address,address,address)._template](./contracts/Baal.sol#L1089) lacks a zero-check on :
		- [template = _template](./contracts/Baal.sol#L1094)

./contracts/Baal.sol#L1089


 - [ ] ID-30
[BaalSummoner.constructor(address,address,address,address)._gnosisSingleton](./contracts/Baal.sol#L1090) lacks a zero-check on :
		- [gnosisSingleton = _gnosisSingleton](./contracts/Baal.sol#L1095)

./contracts/Baal.sol#L1090


 - [ ] ID-31
[BaalSummoner.constructor(address,address,address,address)._gnosisFallbackLibrary](./contracts/Baal.sol#L1091) lacks a zero-check on :
		- [gnosisFallbackLibrary = _gnosisFallbackLibrary](./contracts/Baal.sol#L1096)

./contracts/Baal.sol#L1091


 - [ ] ID-32
[BaalSummoner.constructor(address,address,address,address)._gnosisMultisendLibrary](./contracts/Baal.sol#L1092) lacks a zero-check on :
		- [gnosisMultisendLibrary = _gnosisMultisendLibrary](./contracts/Baal.sol#L1097)

./contracts/Baal.sol#L1092


 - [ ] ID-33
[RageQuitBank.init(address)._baal](./contracts/tools/RageQuitBank.sol#L9) lacks a zero-check on :
		- [baal = _baal](./contracts/tools/RageQuitBank.sol#L10)

./contracts/tools/RageQuitBank.sol#L9


## calls-loop
Impact: Low
Confidence: Medium
 - [ ] ID-34
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) has external calls inside a loop: [require(bool,string)(ISignatureValidator(currentOwner).isValidSignature(data,contractSignature) == EIP1271_MAGIC_VALUE,GS024)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L285)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


 - [ ] ID-35
[Baal._mintShares(address,uint256)](./contracts/Baal.sol#L773-L775) has external calls inside a loop: [sharesToken.mint(to,shares)](./contracts/Baal.sol#L774)

./contracts/Baal.sol#L773-L775


 - [ ] ID-36
[Baal._burnShares(address,uint256)](./contracts/Baal.sol#L793-L795) has external calls inside a loop: [sharesToken.burn(from,shares)](./contracts/Baal.sol#L794)

./contracts/Baal.sol#L793-L795


 - [ ] ID-37
[Baal._mintLoot(address,uint256)](./contracts/Baal.sol#L813-L815) has external calls inside a loop: [lootToken.mint(to,loot)](./contracts/Baal.sol#L814)

./contracts/Baal.sol#L813-L815


 - [ ] ID-38
[Baal._burnLoot(address,uint256)](./contracts/Baal.sol#L833-L835) has external calls inside a loop: [lootToken.burn(from,loot)](./contracts/Baal.sol#L834)

./contracts/Baal.sol#L833-L835


 - [ ] ID-39
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L941-L974) has external calls inside a loop: [cp = sharesToken.getCheckpoint(account,center)](./contracts/Baal.sol#L964-L967)

./contracts/Baal.sol#L941-L974


 - [ ] ID-40
[ShamanMinter.doubler(address[])](./contracts/tools/ShamanMinter.sol#L14-L20) has external calls inside a loop: [amounts[i] = (uint256(sharesToken.balanceOf(members[i])))](./contracts/tools/ShamanMinter.sol#L17)

./contracts/tools/ShamanMinter.sol#L14-L20


## variable-scope
Impact: Low
Confidence: High
 - [ ] ID-41
Variable '[ECDSA.tryRecover(bytes32,bytes).r](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62)' in [ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86) potentially used before declaration: [r = mload(uint256)(signature + 0x20)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L79)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62


## reentrancy-benign
Impact: Low
Confidence: Medium
 - [ ] ID-42
Reentrancy in [Shares._beforeTokenTransfer(address,address,uint256)](./contracts/SharesERC20.sol#L200-L219):
	External calls:
	- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L206-L211)
	State variables written after the call(s):
	- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L217)
		- [checkpoints[delegatee][nCheckpoints] = Checkpoint(timeStamp,newVotes)](./contracts/SharesERC20.sol#L339-L342)
	- [delegates[to] = to](./contracts/SharesERC20.sol#L214)
	- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L217)
		- [numCheckpoints[delegatee] = nCheckpoints + 1](./contracts/SharesERC20.sol#L343)

./contracts/SharesERC20.sol#L200-L219


 - [ ] ID-43
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L265-L332):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L291-L294)
	State variables written after the call(s):
	- [sharesToken = IBaalToken(createClone(_sharesSingleton))](./contracts/Baal.sol#L296)

./contracts/Baal.sol#L265-L332


 - [ ] ID-44
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L265-L332):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L291-L294)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L297)
	State variables written after the call(s):
	- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L299)

./contracts/Baal.sol#L265-L332


 - [ ] ID-45
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L265-L332):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L291-L294)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L297)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L306-L314)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),address(0))](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [status = 1](./contracts/Baal.sol#L331)

./contracts/Baal.sol#L265-L332


 - [ ] ID-46
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L341-L404):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L359)
	State variables written after the call(s):
	- [latestSponsoredProposalId = proposalCount](./contracts/Baal.sol#L388)
	- [proposalCount ++](./contracts/Baal.sol#L366)
	- [proposals[proposalCount] = Proposal(proposalCount,latestSponsoredProposalId,uint32(block.timestamp),uint32(block.timestamp) + votingPeriod,uint32(block.timestamp) + votingPeriod + gracePeriod,expiration,baalGas,0,0,0,(false,false,false,false),msg.sender,proposalDataHash,details)](./contracts/Baal.sol#L367-L384)
	- [proposals[proposalCount] = Proposal(proposalCount,0,0,0,0,expiration,baalGas,0,0,0,(false,false,false,false),address(0),proposalDataHash,details)](./contracts/Baal.sol#L367-L384)

./contracts/Baal.sol#L341-L404


 - [ ] ID-47
Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84):
	External calls:
	- [_transfer(from,to,amount)](./contracts/LootERC20.sol#L76)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L158-L163)
	State variables written after the call(s):
	- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L80)
		- [_allowances[owner][spender] = amount](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L318)

./contracts/LootERC20.sol#L71-L84


 - [ ] ID-48
Reentrancy in [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L98-L111):
	External calls:
	- [_transfer(from,to,amount)](./contracts/SharesERC20.sol#L103)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L206-L211)
	State variables written after the call(s):
	- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/SharesERC20.sol#L107)
		- [_allowances[owner][spender] = amount](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L318)

./contracts/SharesERC20.sol#L98-L111


## reentrancy-events
Impact: Low
Confidence: Medium
 - [ ] ID-49
Reentrancy in [Shares._beforeTokenTransfer(address,address,uint256)](./contracts/SharesERC20.sol#L200-L219):
	External calls:
	- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L206-L211)
	Event emitted after the call(s):
	- [DelegateVotesChanged(delegatee,oldVotes,newVotes)](./contracts/SharesERC20.sol#L347)
		- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L217)

./contracts/SharesERC20.sol#L200-L219


 - [ ] ID-50
Reentrancy in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L647-L682):
	External calls:
	- [_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L658)
		- [lootToken.burn(from,loot)](./contracts/Baal.sol#L834)
	- [_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L663)
		- [sharesToken.burn(from,shares)](./contracts/Baal.sol#L794)
	Event emitted after the call(s):
	- [Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens)](./contracts/Baal.sol#L681)

./contracts/Baal.sol#L647-L682


 - [ ] ID-51
Reentrancy in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43):
	External calls:
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L39)
	Event emitted after the call(s):
	- [ModuleProxyCreation(proxy,masterCopy)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L42)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43


 - [ ] ID-52
Reentrancy in [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194):
	External calls:
	- [Guard(guard).checkTransaction(to,value,data,operation,safeTxGas,baseGas,gasPrice,gasToken,refundReceiver,signatures,msg.sender)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L150-L165)
	External calls sending eth:
	- [payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L184)
		- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)
	Event emitted after the call(s):
	- [ExecutionFailure(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L187)
	- [ExecutionSuccess(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L186)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-53
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L511-L569):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L562)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),address(0))](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [ProcessProposal(id,prop.status[2],prop.status[3])](./contracts/Baal.sol#L568)

./contracts/Baal.sol#L511-L569


 - [ ] ID-54
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L265-L332):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L291-L294)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L297)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L306-L314)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),address(0))](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,_name,_symbol,totalShares(),totalLoot())](./contracts/Baal.sol#L316-L329)

./contracts/Baal.sol#L265-L332


 - [ ] ID-55
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L341-L404):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L359)
	Event emitted after the call(s):
	- [SubmitProposal(proposalCount,proposalDataHash,votingPeriod,proposalData,expiration,baalGas,selfSponsor,block.timestamp,details)](./contracts/Baal.sol#L391-L401)

./contracts/Baal.sol#L341-L404


 - [ ] ID-56
Reentrancy in [TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123):
	External calls:
	- [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)
	Event emitted after the call(s):
	- [TributeProposal(address(baal),token,amount,msg.sender,proposalId)](./contracts/tools/TributeMinion.sol#L122)

./contracts/tools/TributeMinion.sol#L96-L123


 - [ ] ID-57
Reentrancy in [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)](./contracts/Baal.sol#L1135-L1222):
	External calls:
	- [_safe.setup(_owners,1,gnosisMultisendLibrary,_multisendAction,gnosisFallbackLibrary,address(0),0,address(address(0)))](./contracts/Baal.sol#L1191-L1200)
	- [_baal.setUp(_initializer)](./contracts/Baal.sol#L1212)
	Event emitted after the call(s):
	- [SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),address(_safe))](./contracts/Baal.sol#L1214-L1219)

./contracts/Baal.sol#L1135-L1222


 - [ ] ID-58
Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84):
	External calls:
	- [_transfer(from,to,amount)](./contracts/LootERC20.sol#L76)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L158-L163)
	Event emitted after the call(s):
	- [Approval(owner,spender,amount)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L319)
		- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L80)

./contracts/LootERC20.sol#L71-L84


 - [ ] ID-59
Reentrancy in [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L98-L111):
	External calls:
	- [_transfer(from,to,amount)](./contracts/SharesERC20.sol#L103)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L206-L211)
	Event emitted after the call(s):
	- [Approval(owner,spender,amount)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L319)
		- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/SharesERC20.sol#L107)

./contracts/SharesERC20.sol#L98-L111


## timestamp
Impact: Low
Confidence: Medium
 - [ ] ID-60
[Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L341-L404) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L347-L351)

./contracts/Baal.sol#L341-L404


 - [ ] ID-61
[Baal.sponsorProposal(uint32)](./contracts/Baal.sol#L408-L434) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L413-L417)

./contracts/Baal.sol#L408-L434


 - [ ] ID-62
[Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L511-L569) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.expiration != 0 && prop.expiration < block.timestamp](./contracts/Baal.sol#L543)

./contracts/Baal.sol#L511-L569


 - [ ] ID-63
[Baal.cancelProposal(uint32)](./contracts/Baal.sol#L589-L601) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(msg.sender == prop.sponsor || getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable)](./contracts/Baal.sol#L592-L598)

./contracts/Baal.sol#L589-L601


 - [ ] ID-64
[Baal.state(uint32)](./contracts/Baal.sol#L877-L911) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.id == 0](./contracts/Baal.sol#L879)
	- [prop.votingStarts == 0](./contracts/Baal.sol#L887)
	- [block.timestamp <= prop.votingEnds](./contracts/Baal.sol#L891)
	- [block.timestamp <= prop.graceEnds](./contracts/Baal.sol#L895)
	- [prop.noVotes >= prop.yesVotes](./contracts/Baal.sol#L899)

./contracts/Baal.sol#L877-L911


 - [ ] ID-65
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L941-L974) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(timeStamp < block.timestamp,!determined)](./contracts/Baal.sol#L946)
	- [sharesToken.getCheckpoint(account,nCheckpoints - 1).fromTimeStamp <= timeStamp](./contracts/Baal.sol#L953-L955)
	- [sharesToken.getCheckpoint(account,0).fromTimeStamp > timeStamp](./contracts/Baal.sol#L957)
	- [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L968)
	- [cp.fromTimeStamp < timeStamp](./contracts/Baal.sol#L969)

./contracts/Baal.sol#L941-L974


 - [ ] ID-66
[Loot.permit(address,address,uint256,uint256,bytes)](./contracts/LootERC20.sol#L106-L145) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/LootERC20.sol#L141)

./contracts/LootERC20.sol#L106-L145


 - [ ] ID-67
[Shares.permit(address,address,uint256,uint256,bytes)](./contracts/SharesERC20.sol#L154-L193) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/SharesERC20.sol#L189)

./contracts/SharesERC20.sol#L154-L193


 - [ ] ID-68
[Shares.delegateBySig(address,uint256,uint256,bytes)](./contracts/SharesERC20.sol#L232-L263) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(deadline == 0 || deadline < block.timestamp,expired)](./contracts/SharesERC20.sol#L260)

./contracts/SharesERC20.sol#L232-L263


 - [ ] ID-69
[Shares._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/SharesERC20.sol#L323-L348) uses timestamp for comparisons
	Dangerous comparisons:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/SharesERC20.sol#L333-L335)

./contracts/SharesERC20.sol#L323-L348


## assembly
Impact: Informational
Confidence: High
 - [ ] ID-70
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L273-L275)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L281-L284)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


 - [ ] ID-71
[GnosisSafe.getChainId()](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L343-L345)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347


 - [ ] ID-72
[Executor.execute(address,uint256,bytes,Enum.Operation,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L17-L19)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L22-L24)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26


 - [ ] ID-73
[FallbackManager.internalSetFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L17-L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20


 - [ ] ID-74
[FallbackManager.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L35-L51)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52


 - [ ] ID-75
[GuardManager.setGuard(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L37-L39)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41


 - [ ] ID-76
[GuardManager.getGuard()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L46-L48)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49


 - [ ] ID-77
[ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L88-L100)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-78
[ModuleManager.getModulesPaginated(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L129-L131)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132


 - [ ] ID-79
[SecuredTokenTransfer.transferToken(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L19-L33)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34


 - [ ] ID-80
[SignatureDecoder.signatureSplit(bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L24-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35


 - [ ] ID-81
[StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L17-L20)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-82
[StorageAccessible.simulateAndRevert(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L38-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46


 - [ ] ID-83
[CompatibilityFallbackHandler.simulate(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L95-L142)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143


 - [ ] ID-84
[MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L29-L64)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-85
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L28-L42)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


 - [ ] ID-86
[GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L19-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-87
[GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L51-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55


 - [ ] ID-88
[GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L69-L73)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75


 - [ ] ID-89
[ModuleProxyFactory.createProxy(address,bytes32)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L10-L28) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L24-L26)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L10-L28


 - [ ] ID-90
[AddressUpgradeable.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L186-L189)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194


 - [ ] ID-91
[Address.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/Address.sol#L213-L216)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221


 - [ ] ID-92
[ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L67-L71)
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L78-L81)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86


 - [ ] ID-93
[CloneFactory.createClone(address)](./contracts/Baal.sol#L52-L67) uses assembly
	- [INLINE ASM](./contracts/Baal.sol#L54-L66)

./contracts/Baal.sol#L52-L67


 - [ ] ID-94
[console._sendLogPayload(bytes)](./node_modules/hardhat/console.sol#L7-L14) uses assembly
	- [INLINE ASM](./node_modules/hardhat/console.sol#L10-L13)

./node_modules/hardhat/console.sol#L7-L14


## pragma
Impact: Informational
Confidence: High
 - [ ] ID-95
Different versions of Solidity is used:
	- Version used: ['>=0.4.22<0.9.0', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1', '^0.8.7']
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4)
	- [>=0.8.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4)
	- [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2)
	- [^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4)
	- [^0.8.1](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4)
	- [^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4)
	- [>=0.8.0](./contracts/Baal.sol#L10)
	- [>=0.8.0](./contracts/LootERC20.sol#L1)
	- [>=0.8.0](./contracts/SharesERC20.sol#L1)
	- [^0.8.7](./contracts/fixtures/GnosisImports.sol#L2)
	- [>=0.8.0](./contracts/mock/MockBaal.sol#L2)
	- [>=0.8.0](./contracts/tools/ShamanMinter.sol#L2)
	- [>=0.8.0](./contracts/tools/TributeMinion.sol#L2)
	- [>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


## dead-code
Impact: Informational
Confidence: Medium
 - [ ] ID-96
[Baal._safeTransferFrom(address,address,address,uint256)](./contracts/Baal.sol#L1053-L1066) is never used and should be removed

./contracts/Baal.sol#L1053-L1066


## solc-version
Impact: Informational
Confidence: High
 - [ ] ID-97
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


 - [ ] ID-98
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2


 - [ ] ID-99
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2


 - [ ] ID-100
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2


 - [ ] ID-101
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2


 - [ ] ID-102
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2


 - [ ] ID-103
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2


 - [ ] ID-104
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2


 - [ ] ID-105
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2


 - [ ] ID-106
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2


 - [ ] ID-107
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2


 - [ ] ID-108
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2


 - [ ] ID-109
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2


 - [ ] ID-110
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2


 - [ ] ID-111
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2


 - [ ] ID-112
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2


 - [ ] ID-113
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2


 - [ ] ID-114
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2


 - [ ] ID-115
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2


 - [ ] ID-116
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2


 - [ ] ID-117
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2


 - [ ] ID-118
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2


 - [ ] ID-119
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2


 - [ ] ID-120
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2


 - [ ] ID-121
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2


 - [ ] ID-122
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2


 - [ ] ID-123
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2


 - [ ] ID-124
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4


 - [ ] ID-125
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4


 - [ ] ID-126
Pragma version[>=0.8.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2) allows old versions

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2


 - [ ] ID-127
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2


 - [ ] ID-128
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2


 - [ ] ID-129
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4


 - [ ] ID-130
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2


 - [ ] ID-131
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4


 - [ ] ID-132
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4


 - [ ] ID-133
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4


 - [ ] ID-134
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4


 - [ ] ID-135
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4


 - [ ] ID-136
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4


 - [ ] ID-137
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4


 - [ ] ID-138
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4


 - [ ] ID-139
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4


 - [ ] ID-140
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Address.sol#L4


 - [ ] ID-141
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Context.sol#L4


 - [ ] ID-142
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4


 - [ ] ID-143
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4


 - [ ] ID-144
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4


 - [ ] ID-145
Pragma version[>=0.8.0](./contracts/Baal.sol#L10) allows old versions

./contracts/Baal.sol#L10


 - [ ] ID-146
Pragma version[>=0.8.0](./contracts/LootERC20.sol#L1) allows old versions

./contracts/LootERC20.sol#L1


 - [ ] ID-147
Pragma version[>=0.8.0](./contracts/SharesERC20.sol#L1) allows old versions

./contracts/SharesERC20.sol#L1


 - [ ] ID-148
Pragma version[>=0.8.0](./contracts/mock/MockBaal.sol#L2) allows old versions

./contracts/mock/MockBaal.sol#L2


 - [ ] ID-149
Pragma version[>=0.8.0](./contracts/tools/ShamanMinter.sol#L2) allows old versions

./contracts/tools/ShamanMinter.sol#L2


 - [ ] ID-150
Pragma version[>=0.8.0](./contracts/tools/TributeMinion.sol#L2) allows old versions

./contracts/tools/TributeMinion.sol#L2


 - [ ] ID-151
Pragma version[>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2) is too complex

./node_modules/hardhat/console.sol#L2


 - [ ] ID-152
Pragma version[>=0.8.0](./contracts/mock/TestERC20.sol#L2) allows old versions

./contracts/mock/TestERC20.sol#L2


 - [ ] ID-153
Pragma version[>=0.8.0](./contracts/tools/Poster.sol#L14) allows old versions

./contracts/tools/Poster.sol#L14


 - [ ] ID-154
Pragma version[>=0.8.0](./contracts/tools/RageQuitBank.sol#L2) allows old versions

./contracts/tools/RageQuitBank.sol#L2


## low-level-calls
Impact: Informational
Confidence: High
 - [ ] ID-155
Low level call in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43):
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L39)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43


 - [ ] ID-156
Low level call in [AddressUpgradeable.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L63)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65


 - [ ] ID-157
Low level call in [AddressUpgradeable.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L137)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139


 - [ ] ID-158
Low level call in [AddressUpgradeable.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L164)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166


 - [ ] ID-159
Low level call in [Address.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts/utils/Address.sol#L63)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65


 - [ ] ID-160
Low level call in [Address.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L137)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139


 - [ ] ID-161
Low level call in [Address.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L164)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166


 - [ ] ID-162
Low level call in [Address.functionDelegateCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193):
	- [(success,returndata) = target.delegatecall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L191)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193


 - [ ] ID-163
Low level call in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L341-L404):
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L359)

./contracts/Baal.sol#L341-L404


 - [ ] ID-164
Low level call in [Baal.executeAsBaal(address,uint256,bytes)](./contracts/Baal.sol#L609-L616):
	- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L614)

./contracts/Baal.sol#L609-L616


 - [ ] ID-165
Low level call in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L647-L682):
	- [(balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(target)))](./contracts/Baal.sol#L667-L669)

./contracts/Baal.sol#L647-L682


 - [ ] ID-166
Low level call in [Baal._safeTransferFrom(address,address,address,uint256)](./contracts/Baal.sol#L1053-L1066):
	- [(success,data) = token.call(abi.encodeWithSelector(0x23b872dd,from,to,amount))](./contracts/Baal.sol#L1059-L1061)

./contracts/Baal.sol#L1053-L1066


## missing-inheritance
Impact: Informational
Confidence: High
 - [ ] ID-167
[BaseGuard](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38) should inherit from [Guard](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L7-L23)

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38


## naming-convention
Impact: Informational
Confidence: High
 - [ ] ID-168
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76


 - [ ] ID-169
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77


 - [ ] ID-170
Parameter [GnosisSafe.encodeTransactionData(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375


 - [ ] ID-171
Parameter [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418


 - [ ] ID-172
Parameter [OwnerManager.setupOwners(address[],uint256)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-173
Parameter [OwnerManager.setupOwners(address[],uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-174
Parameter [OwnerManager.addOwnerWithThreshold(address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51


 - [ ] ID-175
Parameter [OwnerManager.removeOwner(address,address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73


 - [ ] ID-176
Parameter [OwnerManager.changeThreshold(uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117


 - [ ] ID-177
Parameter [SignMessageLib.signMessage(bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20


 - [ ] ID-178
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-179
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-180
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._dataHash](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-181
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-182
Parameter [GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43


 - [ ] ID-183
Parameter [GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62


 - [ ] ID-184
Parameter [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83


 - [ ] ID-185
Parameter [GnosisSafeProxyFactory.calculateCreateProxyWithNonceAddress(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100


 - [ ] ID-186
Parameter [Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-187
Parameter [Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-188
Parameter [Guardable.setGuard(address)._guard](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L16) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L16


 - [ ] ID-189
Function [OwnableUpgradeable.__Ownable_init()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31


 - [ ] ID-190
Function [OwnableUpgradeable.__Ownable_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35


 - [ ] ID-191
Variable [OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87


 - [ ] ID-192
Function [ContextUpgradeable.__Context_init()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19


 - [ ] ID-193
Function [ContextUpgradeable.__Context_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22


 - [ ] ID-194
Variable [ContextUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36


 - [ ] ID-195
Parameter [Baal.setUp(bytes)._initializationParams](./contracts/Baal.sol#L265) is not in mixedCase

./contracts/Baal.sol#L265


 - [ ] ID-196
Parameter [Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L610) is not in mixedCase

./contracts/Baal.sol#L610


 - [ ] ID-197
Parameter [Baal.executeAsBaal(address,uint256,bytes)._value](./contracts/Baal.sol#L611) is not in mixedCase

./contracts/Baal.sol#L611


 - [ ] ID-198
Parameter [Baal.executeAsBaal(address,uint256,bytes)._data](./contracts/Baal.sol#L612) is not in mixedCase

./contracts/Baal.sol#L612


 - [ ] ID-199
Parameter [Baal.setShamans(address[],uint256[])._shamans](./contracts/Baal.sol#L691) is not in mixedCase

./contracts/Baal.sol#L691


 - [ ] ID-200
Parameter [Baal.setShamans(address[],uint256[])._permissions](./contracts/Baal.sol#L692) is not in mixedCase

./contracts/Baal.sol#L692


 - [ ] ID-201
Parameter [Baal.setGovernanceConfig(bytes)._governanceConfig](./contracts/Baal.sol#L839) is not in mixedCase

./contracts/Baal.sol#L839


 - [ ] ID-202
Parameter [Baal.hashOperation(bytes)._transactions](./contracts/Baal.sol#L1025) is not in mixedCase

./contracts/Baal.sol#L1025


 - [ ] ID-203
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._calls](./contracts/Baal.sol#L1100) is not in mixedCase

./contracts/Baal.sol#L1100


 - [ ] ID-204
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._target](./contracts/Baal.sol#L1100) is not in mixedCase

./contracts/Baal.sol#L1100


 - [ ] ID-205
Parameter [BaalSummoner.summonBaal(address)._safe](./contracts/Baal.sol#L1122) is not in mixedCase

./contracts/Baal.sol#L1122


 - [ ] ID-206
Parameter [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)._saltNonce](./contracts/Baal.sol#L1138) is not in mixedCase

./contracts/Baal.sol#L1138


 - [ ] ID-207
Parameter [MockBaal.mintLoot(address,uint256)._to](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-208
Parameter [MockBaal.mintLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-209
Parameter [MockBaal.burnLoot(address,uint256)._from](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-210
Parameter [MockBaal.burnLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-211
Parameter [ShamanMinter.init(address)._baal](./contracts/tools/ShamanMinter.sol#L9) is not in mixedCase

./contracts/tools/ShamanMinter.sol#L9


 - [ ] ID-212
Parameter [TributeMinion.releaseEscrow(address,uint32)._baal](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-213
Parameter [TributeMinion.releaseEscrow(address,uint32)._proposalId](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-214
Contract [console](./node_modules/hardhat/console.sol#L4-L1532) is not in CapWords

./node_modules/hardhat/console.sol#L4-L1532


 - [ ] ID-215
Parameter [RageQuitBank.init(address)._baal](./contracts/tools/RageQuitBank.sol#L9) is not in mixedCase

./contracts/tools/RageQuitBank.sol#L9


## redundant-statements
Impact: Informational
Confidence: High
 - [ ] ID-216
Redundant expression "[targetContract](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91


 - [ ] ID-217
Redundant expression "[calldataPayload](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92


## reentrancy-unlimited-gas
Impact: Informational
Confidence: Medium
 - [ ] ID-218
Reentrancy in [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194):
	External calls:
	- [payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L184)
		- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)
	Event emitted after the call(s):
	- [ExecutionFailure(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L187)
	- [ExecutionSuccess(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L186)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-219
Reentrancy in [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L75-L97):
	External calls:
	- [handlePayment(payment,0,1,paymentToken,paymentReceiver)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L94)
		- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)
	Event emitted after the call(s):
	- [SafeSetup(msg.sender,_owners,_threshold,to,fallbackHandler)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L96)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L75-L97


## too-many-digits
Impact: Informational
Confidence: Medium
 - [ ] ID-220
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses literals with too many digits:
	- [calldataload(uint256)(0) == 0xa619486e00000000000000000000000000000000000000000000000000000000](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L31-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


 - [ ] ID-221
[CloneFactory.createClone(address)](./contracts/Baal.sol#L52-L67) uses literals with too many digits:
	- [mstore(uint256,uint256)(clone_createClone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./contracts/Baal.sol#L56-L59)

./contracts/Baal.sol#L52-L67


 - [ ] ID-222
[CloneFactory.createClone(address)](./contracts/Baal.sol#L52-L67) uses literals with too many digits:
	- [mstore(uint256,uint256)(clone_createClone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)](./contracts/Baal.sol#L61-L64)

./contracts/Baal.sol#L52-L67


 - [ ] ID-223
[console.slitherConstructorConstantVariables()](./node_modules/hardhat/console.sol#L4-L1532) uses literals with too many digits:
	- [CONSOLE_ADDRESS = address(0x000000000000000000636F6e736F6c652e6c6f67)](./node_modules/hardhat/console.sol#L5)

./node_modules/hardhat/console.sol#L4-L1532


## unimplemented-functions
Impact: Informational
Confidence: High
 - [ ] ID-224
[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144) does not implement functions:
	- [DefaultCallbackHandler.onERC1155BatchReceived(address,address,uint256[],uint256[],bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L25-L33)
	- [DefaultCallbackHandler.onERC1155Received(address,address,uint256,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L15-L23)
	- [DefaultCallbackHandler.onERC721Received(address,address,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L35-L42)
	- [DefaultCallbackHandler.supportsInterface(bytes4)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L55-L60)
	- [DefaultCallbackHandler.tokensReceived(address,address,address,uint256,bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L44-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144


 - [ ] ID-225
[BaseGuard](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38) does not implement functions:
	- [BaseGuard.checkAfterExecution(bytes32,bool)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L37)
	- [BaseGuard.checkTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes,address)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L23-L35)

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38


## unused-state
Impact: Informational
Confidence: High
 - [ ] ID-226
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-227
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-228
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-229
[GnosisSafeStorage.modules](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10


 - [ ] ID-230
[GnosisSafeStorage.owners](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12


 - [ ] ID-231
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-232
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-233
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-234
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


 - [ ] ID-235
[GnosisSafeStorage.approvedHashes](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20


 - [ ] ID-236
[CompatibilityFallbackHandler.SIMULATE_SELECTOR](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16) is never used in [CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16


 - [ ] ID-237
[OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87) is never used in [Baal](./contracts/Baal.sol#L72-L1067)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L87


## constable-states
Impact: Optimization
Confidence: High
 - [ ] ID-238
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-239
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


 - [ ] ID-240
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-241
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-242
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-243
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-244
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-245
[RageQuitBank.lootRate](./contracts/tools/RageQuitBank.sol#L6) should be constant

./contracts/tools/RageQuitBank.sol#L6


 - [ ] ID-246
[RageQuitBank.shareRate](./contracts/tools/RageQuitBank.sol#L7) should be constant

./contracts/tools/RageQuitBank.sol#L7


## external-function
Impact: Optimization
Confidence: High
 - [ ] ID-247
execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) should be declared external:
	- [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-248
getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256) should be declared external:
	- [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421


 - [ ] ID-249
setFallbackHandler(address) should be declared external:
	- [FallbackManager.setFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29


 - [ ] ID-250
enableModule(address) should be declared external:
	- [ModuleManager.enableModule(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40


 - [ ] ID-251
disableModule(address,address) should be declared external:
	- [ModuleManager.disableModule(address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54


 - [ ] ID-252
execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) should be declared external:
	- [ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-253
isModuleEnabled(address) should be declared external:
	- [ModuleManager.isModuleEnabled(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107


 - [ ] ID-254
addOwnerWithThreshold(address,uint256) should be declared external:
	- [OwnerManager.addOwnerWithThreshold(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62


 - [ ] ID-255
removeOwner(address,address,uint256) should be declared external:
	- [OwnerManager.removeOwner(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86


 - [ ] ID-256
swapOwner(address,address,address) should be declared external:
	- [OwnerManager.swapOwner(address,address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111


 - [ ] ID-257
getThreshold() should be declared external:
	- [OwnerManager.getThreshold()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128


 - [ ] ID-258
isOwner(address) should be declared external:
	- [OwnerManager.isOwner(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132


 - [ ] ID-259
getOwners() should be declared external:
	- [OwnerManager.getOwners()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148


 - [ ] ID-260
getStorageAt(uint256,uint256) should be declared external:
	- [StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-261
isValidSignature(bytes,bytes) should be declared external:
	- [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38)
	- [ISignatureValidator.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38


 - [ ] ID-262
getMessageHash(bytes) should be declared external:
	- [CompatibilityFallbackHandler.getMessageHash(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45


 - [ ] ID-263
multiSend(bytes) should be declared external:
	- [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-264
createProxy(address,bytes) should be declared external:
	- [GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-265
proxyRuntimeCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyRuntimeCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30


 - [ ] ID-266
proxyCreationCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyCreationCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35


 - [ ] ID-267
createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback) should be declared external:
	- [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91


 - [ ] ID-268
setAvatar(address) should be declared external:
	- [Module.setAvatar(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27


 - [ ] ID-269
setTarget(address) should be declared external:
	- [Module.setTarget(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35


 - [ ] ID-270
setUp(bytes) should be declared external:
	- [Baal.setUp(bytes)](./contracts/Baal.sol#L265-L332)
	- [FactoryFriendly.setUp(bytes)](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L9)

./contracts/Baal.sol#L265-L332


 - [ ] ID-271
deployModule(address,bytes,uint256) should be declared external:
	- [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L43


 - [ ] ID-272
renounceOwnership() should be declared external:
	- [OwnableUpgradeable.renounceOwnership()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L59-L61)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L59-L61


 - [ ] ID-273
renounceOwnership() should be declared external:
	- [Ownable.renounceOwnership()](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L54-L56)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L54-L56


 - [ ] ID-274
transferOwnership(address) should be declared external:
	- [Ownable.transferOwnership(address)](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L62-L65)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L62-L65


 - [ ] ID-275
name() should be declared external:
	- [ERC20.name()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64)
	- [Loot.name()](./contracts/LootERC20.sol#L57-L59)
	- [Shares.name()](./contracts/SharesERC20.sol#L84-L86)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64


 - [ ] ID-276
symbol() should be declared external:
	- [ERC20.symbol()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72)
	- [Loot.symbol()](./contracts/LootERC20.sol#L62-L64)
	- [Shares.symbol()](./contracts/SharesERC20.sol#L89-L91)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72


 - [ ] ID-277
decimals() should be declared external:
	- [ERC20.decimals()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89


 - [ ] ID-278
transfer(address,uint256) should be declared external:
	- [ERC20.transfer(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117


 - [ ] ID-279
approve(address,uint256) should be declared external:
	- [ERC20.approve(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140


 - [ ] ID-280
transferFrom(address,address,uint256) should be declared external:
	- [ERC20.transferFrom(address,address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167)
	- [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84)
	- [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L98-L111)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167


 - [ ] ID-281
increaseAllowance(address,uint256) should be declared external:
	- [ERC20.increaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185


 - [ ] ID-282
decreaseAllowance(address,uint256) should be declared external:
	- [ERC20.decreaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210


 - [ ] ID-283
getProposalStatus(uint32) should be declared external:
	- [Baal.getProposalStatus(uint32)](./contracts/Baal.sol#L916-L918)

./contracts/Baal.sol#L916-L918


 - [ ] ID-284
setUp(string,string) should be declared external:
	- [Loot.setUp(string,string)](./contracts/LootERC20.sol#L47-L54)

./contracts/LootERC20.sol#L47-L54


 - [ ] ID-285
mint(address,uint256) should be declared external:
	- [Loot.mint(address,uint256)](./contracts/LootERC20.sol#L89-L91)

./contracts/LootERC20.sol#L89-L91


 - [ ] ID-286
burn(address,uint256) should be declared external:
	- [Loot.burn(address,uint256)](./contracts/LootERC20.sol#L96-L98)

./contracts/LootERC20.sol#L96-L98


 - [ ] ID-287
setUp(string,string) should be declared external:
	- [Shares.setUp(string,string)](./contracts/SharesERC20.sol#L74-L81)

./contracts/SharesERC20.sol#L74-L81


 - [ ] ID-288
mint(address,uint256) should be declared external:
	- [Shares.mint(address,uint256)](./contracts/SharesERC20.sol#L116-L134)

./contracts/SharesERC20.sol#L116-L134


 - [ ] ID-289
burn(address,uint256) should be declared external:
	- [Shares.burn(address,uint256)](./contracts/SharesERC20.sol#L139-L146)

./contracts/SharesERC20.sol#L139-L146


 - [ ] ID-290
submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string) should be declared external:
	- [TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123)

./contracts/tools/TributeMinion.sol#L96-L123


 - [ ] ID-291
post(string,string) should be declared external:
	- [Poster.post(string,string)](./contracts/tools/Poster.sol#L20-L22)

./contracts/tools/Poster.sol#L20-L22


./ analyzed (67 contracts with 77 detectors), 292 result(s) found