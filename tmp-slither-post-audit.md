 slither ./ --checklist --markdown-root ./ --exclude-dependencies
'npx hardhat compile --force' running
Generating typings for: 66 artifacts in dir: src/types for target: ethers-v5
Successfully generated 188 typings!
Compiled 59 Solidity files successfully

Missing function 'value'

GnosisSafe.handlePayment(uint256,uint256,uint256,address,address) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#196-213) sends eth to arbitrary user
	Dangerous calls:
	- require(bool,string)(receiver.send(payment),GS011) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#208)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#functions-that-send-ether-to-arbitrary-destinations

TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8) (contracts/mock/TestAvatar.sol#32-41) uses delegatecall to a input-controlled function id
	- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#39)
TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8) (contracts/mock/TestAvatar.sol#43-52) uses delegatecall to a input-controlled function id
	- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#50)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#controlled-delegatecall

IERC165 is re-used:
	- IERC165 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#5-15)
	- IERC165 (node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#15-25)
Initializable is re-used:
	- Initializable (node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#57-138)
	- Initializable (node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#57-138)
IERC20 is re-used:
	- IERC20 (node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#9-82)
	- IERC20 (contracts/tools/TributeMinion.sol#7-9)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#name-reused

Loot._name (contracts/LootERC20.sol#16) shadows:
	- ERC20._name (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#42)
Loot._symbol (contracts/LootERC20.sol#17) shadows:
	- ERC20._symbol (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#43)
Shares._name (contracts/SharesERC20.sol#24) shadows:
	- ERC20._name (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#42)
Shares._symbol (contracts/SharesERC20.sol#25) shadows:
	- ERC20._symbol (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#43)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#state-variable-shadowing

Baal._safeTransfer(address,address,uint256) (contracts/Baal.sol#1074-1089) uses a dangerous strict equality:
	- require(bool,string)(success && (data.length == 0 || abi.decode(data,(bool))),transfer failed) (contracts/Baal.sol#1085-1088)
Baal.getPriorVotes(address,uint256) (contracts/Baal.sol#971-1004) uses a dangerous strict equality:
	- cp.fromTimeStamp == timeStamp (contracts/Baal.sol#998)
Baal.state(uint32) (contracts/Baal.sol#907-941) uses a dangerous strict equality:
	- prop.id == 0 (contracts/Baal.sol#909)
Baal.state(uint32) (contracts/Baal.sol#907-941) uses a dangerous strict equality:
	- prop.votingStarts == 0 (contracts/Baal.sol#917)
Shares._writeCheckpoint(address,uint256,uint256,uint256) (contracts/SharesERC20.sol#314-339) uses a dangerous strict equality:
	- nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp (contracts/SharesERC20.sol#324-326)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#dangerous-strict-equalities

Contract locking ether found:
	Contract MultiSend (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#9-66) has payable functions:
	 - MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65)
	But does not have a function to withdraw the ether
Contract locking ether found:
	Contract GnosisSafeProxy (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#13-44) has payable functions:
	 - GnosisSafeProxy.fallback() (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#26-43)
	But does not have a function to withdraw the ether
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#contracts-that-lock-ether

Reentrancy in Baal.processProposal(uint32,bytes) (contracts/Baal.sol#538-596):
	External calls:
	- success = processActionProposal(proposalData) (contracts/Baal.sol#589)
		- IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#51-65)
		- success = IAvatar(target).execTransactionFromModule(to,value,data,operation) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#67-72)
		- IGuard(guard).checkAfterExecution(bytes32(0x),success) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#74)
	State variables written after the call(s):
	- prop.status[3] = true (contracts/Baal.sol#591)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-1

Baal._ragequit(address,uint256,uint256,address[]).i (contracts/Baal.sol#692) is a local variable never initialized
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#uninitialized-local-variables

TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string) (contracts/tools/TributeMinion.sol#96-123) ignores return value by baal.submitProposal(encodedProposal,expiration,0,details) (contracts/tools/TributeMinion.sol#121)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#unused-return

TestAvatar.enableModule(address)._module (contracts/mock/TestAvatar.sol#16) lacks a zero-check on :
		- module = _module (contracts/mock/TestAvatar.sol#17)
TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8).to (contracts/mock/TestAvatar.sol#33) lacks a zero-check on :
		- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#39)
		- (success,None) = to.call{value: value}(data) (contracts/mock/TestAvatar.sol#40)
TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8).to (contracts/mock/TestAvatar.sol#44) lacks a zero-check on :
		- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#50)
		- (success,returnData) = to.call{value: value}(data) (contracts/mock/TestAvatar.sol#51)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#missing-zero-address-validation

Module.setAvatar(address)._avatar (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#23) lacks a zero-check on :
		- avatar = _avatar (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#25)
Module.setTarget(address)._target (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#31) lacks a zero-check on :
		- target = _target (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#33)
Baal.setUp(bytes)._avatar (contracts/Baal.sol#303) lacks a zero-check on :
		- avatar = _avatar (contracts/Baal.sol#314)
		- target = _avatar (contracts/Baal.sol#315)
Baal.setUp(bytes)._multisendLibrary (contracts/Baal.sol#302) lacks a zero-check on :
		- multisendLibrary = _multisendLibrary (contracts/Baal.sol#326)
Baal.executeAsBaal(address,uint256,bytes)._to (contracts/Baal.sol#637) lacks a zero-check on :
		- (success) = _to.call{value: _value}(_data) (contracts/Baal.sol#641)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._template (contracts/Baal.sol#1124) lacks a zero-check on :
		- template = _template (contracts/Baal.sol#1133)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisSingleton (contracts/Baal.sol#1125) lacks a zero-check on :
		- gnosisSingleton = _gnosisSingleton (contracts/Baal.sol#1134)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisFallbackLibrary (contracts/Baal.sol#1126) lacks a zero-check on :
		- gnosisFallbackLibrary = _gnosisFallbackLibrary (contracts/Baal.sol#1135)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisMultisendLibrary (contracts/Baal.sol#1127) lacks a zero-check on :
		- gnosisMultisendLibrary = _gnosisMultisendLibrary (contracts/Baal.sol#1136)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._lootSingleton (contracts/Baal.sol#1130) lacks a zero-check on :
		- lootSingleton = _lootSingleton (contracts/Baal.sol#1141)
BaalSummoner.constructor(address,address,address,address,address,address,address,address)._sharesSingleton (contracts/Baal.sol#1131) lacks a zero-check on :
		- sharesSingleton = _sharesSingleton (contracts/Baal.sol#1142)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#missing-zero-address-validation

GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#240-304) has external calls inside a loop: require(bool,string)(ISignatureValidator(currentOwner).isValidSignature(data,contractSignature) == EIP1271_MAGIC_VALUE,GS024) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#285)
Baal._mintShares(address,uint256) (contracts/Baal.sol#803-805) has external calls inside a loop: sharesToken.mint(to,shares) (contracts/Baal.sol#804)
Baal._burnShares(address,uint256) (contracts/Baal.sol#823-825) has external calls inside a loop: sharesToken.burn(from,shares) (contracts/Baal.sol#824)
Baal._mintLoot(address,uint256) (contracts/Baal.sol#843-845) has external calls inside a loop: lootToken.mint(to,loot) (contracts/Baal.sol#844)
Baal._burnLoot(address,uint256) (contracts/Baal.sol#863-865) has external calls inside a loop: lootToken.burn(from,loot) (contracts/Baal.sol#864)
Baal.getPriorVotes(address,uint256) (contracts/Baal.sol#971-1004) has external calls inside a loop: cp = sharesToken.getCheckpoint(account,center) (contracts/Baal.sol#994-997)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation/#calls-inside-a-loop

Variable 'ECDSA.tryRecover(bytes32,bytes).r (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#62)' in ECDSA.tryRecover(bytes32,bytes) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#57-88) potentially used before declaration: r = mload(uint256)(signature + 0x20) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#81)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#pre-declaration-usage-of-local-variables

Reentrancy in Shares._beforeTokenTransfer(address,address,uint256) (contracts/SharesERC20.sol#192-210):
	External calls:
	- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable) (contracts/SharesERC20.sol#198-203)
	State variables written after the call(s):
	- _moveDelegates(delegates[from],delegates[to],amount) (contracts/SharesERC20.sol#209)
		- checkpoints[delegatee][nCheckpoints] = Checkpoint(timeStamp,newVotes) (contracts/SharesERC20.sol#330-333)
	- delegates[to] = to (contracts/SharesERC20.sol#206)
	- _moveDelegates(delegates[from],delegates[to],amount) (contracts/SharesERC20.sol#209)
		- numCheckpoints[delegatee] = nCheckpoints + 1 (contracts/SharesERC20.sol#334)
Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#292-359):
	External calls:
	- lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT))) (contracts/Baal.sol#318-321)
	State variables written after the call(s):
	- sharesToken = IBaalToken(createClone(_sharesSingleton)) (contracts/Baal.sol#323)
Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#292-359):
	External calls:
	- lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT))) (contracts/Baal.sol#318-321)
	- sharesToken.setUp(_name,_symbol) (contracts/Baal.sol#324)
	State variables written after the call(s):
	- multisendLibrary = _multisendLibrary (contracts/Baal.sol#326)
Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#292-359):
	External calls:
	- lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT))) (contracts/Baal.sol#318-321)
	- sharesToken.setUp(_name,_symbol) (contracts/Baal.sol#324)
	- require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure) (contracts/Baal.sol#333-341)
		- IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#51-65)
		- success = IAvatar(target).execTransactionFromModule(to,value,data,operation) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#67-72)
		- IGuard(guard).checkAfterExecution(bytes32(0x),success) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#74)
	State variables written after the call(s):
	- status = 1 (contracts/Baal.sol#358)
Reentrancy in Baal.submitProposal(bytes,uint32,uint256,string) (contracts/Baal.sol#368-431):
	External calls:
	- (_success) = target.call{value: msg.value}() (contracts/Baal.sol#386)
	State variables written after the call(s):
	- latestSponsoredProposalId = proposalCount (contracts/Baal.sol#415)
	- proposalCount ++ (contracts/Baal.sol#393)
	- proposals[proposalCount] = Proposal(proposalCount,latestSponsoredProposalId,uint32(block.timestamp),uint32(block.timestamp) + votingPeriod,uint32(block.timestamp) + votingPeriod + gracePeriod,expiration,baalGas,0,0,0,(false,false,false,false),msg.sender,proposalDataHash,details) (contracts/Baal.sol#394-411)
	- proposals[proposalCount] = Proposal(proposalCount,0,0,0,0,expiration,baalGas,0,0,0,(false,false,false,false),address(0),proposalDataHash,details) (contracts/Baal.sol#394-411)
Reentrancy in Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#68-81):
	External calls:
	- _transfer(from,to,amount) (contracts/LootERC20.sol#73)
		- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable) (contracts/LootERC20.sol#155-160)
	State variables written after the call(s):
	- _approve(from,msg.sender,currentAllowance - amount) (contracts/LootERC20.sol#77)
		- _allowances[owner][spender] = amount (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#318)
Reentrancy in Shares.transferFrom(address,address,uint256) (contracts/SharesERC20.sol#94-107):
	External calls:
	- _transfer(from,to,amount) (contracts/SharesERC20.sol#99)
		- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable) (contracts/SharesERC20.sol#198-203)
	State variables written after the call(s):
	- _approve(from,msg.sender,currentAllowance - amount) (contracts/SharesERC20.sol#103)
		- _allowances[owner][spender] = amount (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#318)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-2

Reentrancy in Shares._beforeTokenTransfer(address,address,uint256) (contracts/SharesERC20.sol#192-210):
	External calls:
	- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable) (contracts/SharesERC20.sol#198-203)
	Event emitted after the call(s):
	- DelegateVotesChanged(delegatee,oldVotes,newVotes) (contracts/SharesERC20.sol#338)
		- _moveDelegates(delegates[from],delegates[to],amount) (contracts/SharesERC20.sol#209)
Reentrancy in Baal._ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#674-712):
	External calls:
	- _burnLoot(msg.sender,lootToBurn) (contracts/Baal.sol#684)
		- lootToken.burn(from,loot) (contracts/Baal.sol#864)
	- _burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#689)
		- sharesToken.burn(from,shares) (contracts/Baal.sol#824)
	Event emitted after the call(s):
	- Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens) (contracts/Baal.sol#711)
Reentrancy in ModuleProxyFactory.deployModule(address,bytes,uint256) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#36-49):
	External calls:
	- (success) = proxy.call(initializer) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#45)
	Event emitted after the call(s):
	- ModuleProxyCreation(proxy,masterCopy) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#48)
Reentrancy in GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#111-194):
	External calls:
	- Guard(guard).checkTransaction(to,value,data,operation,safeTxGas,baseGas,gasPrice,gasToken,refundReceiver,signatures,msg.sender) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#150-165)
	External calls sending eth:
	- payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#184)
		- require(bool,string)(receiver.send(payment),GS011) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#208)
	Event emitted after the call(s):
	- ExecutionFailure(txHash,payment) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#187)
	- ExecutionSuccess(txHash,payment) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#186)
Reentrancy in Baal.processProposal(uint32,bytes) (contracts/Baal.sol#538-596):
	External calls:
	- success = processActionProposal(proposalData) (contracts/Baal.sol#589)
		- IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#51-65)
		- success = IAvatar(target).execTransactionFromModule(to,value,data,operation) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#67-72)
		- IGuard(guard).checkAfterExecution(bytes32(0x),success) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#74)
	Event emitted after the call(s):
	- ProcessProposal(id,prop.status[2],prop.status[3]) (contracts/Baal.sol#595)
Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#292-359):
	External calls:
	- lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT))) (contracts/Baal.sol#318-321)
	- sharesToken.setUp(_name,_symbol) (contracts/Baal.sol#324)
	- require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure) (contracts/Baal.sol#333-341)
		- IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#51-65)
		- success = IAvatar(target).execTransactionFromModule(to,value,data,operation) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#67-72)
		- IGuard(guard).checkAfterExecution(bytes32(0x),success) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#74)
	Event emitted after the call(s):
	- SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,_name,_symbol,totalShares(),totalLoot()) (contracts/Baal.sol#343-356)
Reentrancy in Baal.submitProposal(bytes,uint32,uint256,string) (contracts/Baal.sol#368-431):
	External calls:
	- (_success) = target.call{value: msg.value}() (contracts/Baal.sol#386)
	Event emitted after the call(s):
	- SubmitProposal(proposalCount,proposalDataHash,votingPeriod,proposalData,expiration,baalGas,selfSponsor,block.timestamp,details) (contracts/Baal.sol#418-428)
Reentrancy in TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string) (contracts/tools/TributeMinion.sol#96-123):
	External calls:
	- baal.submitProposal(encodedProposal,expiration,0,details) (contracts/tools/TributeMinion.sol#121)
	Event emitted after the call(s):
	- TributeProposal(address(baal),token,amount,msg.sender,proposalId) (contracts/tools/TributeMinion.sol#122)
Reentrancy in BaalSummoner.summonBaal(bytes,bytes[],uint256) (contracts/Baal.sol#1168-1212):
	External calls:
	- _baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce)) (contracts/Baal.sol#1185)
	- _baal.setUp(_initializer) (contracts/Baal.sol#1201)
	Event emitted after the call(s):
	- SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safeAddr,true) (contracts/Baal.sol#1203-1209)
Reentrancy in BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256) (contracts/Baal.sol#1261-1305):
	External calls:
	- _baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce)) (contracts/Baal.sol#1275)
	- _safe = deployAndSetupSafe(address(_baal),_saltNonce) (contracts/Baal.sol#1277)
		- _safe = GnosisSafe(address(gnosisSafeProxyFactory.createProxy(gnosisSingleton,abi.encodePacked(_saltNonce)))) (contracts/Baal.sol#1216-1223)
		- _safe.setup(_owners,1,gnosisMultisendLibrary,_multisendAction,gnosisFallbackLibrary,address(0),0,address(address(0))) (contracts/Baal.sol#1247-1256)
	- _baal.setUp(_initializer) (contracts/Baal.sol#1294)
	Event emitted after the call(s):
	- SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safe,false) (contracts/Baal.sol#1296-1302)
Reentrancy in Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#68-81):
	External calls:
	- _transfer(from,to,amount) (contracts/LootERC20.sol#73)
		- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable) (contracts/LootERC20.sol#155-160)
	Event emitted after the call(s):
	- Approval(owner,spender,amount) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#319)
		- _approve(from,msg.sender,currentAllowance - amount) (contracts/LootERC20.sol#77)
Reentrancy in Shares.transferFrom(address,address,uint256) (contracts/SharesERC20.sol#94-107):
	External calls:
	- _transfer(from,to,amount) (contracts/SharesERC20.sol#99)
		- require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable) (contracts/SharesERC20.sol#198-203)
	Event emitted after the call(s):
	- Approval(owner,spender,amount) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#319)
		- _approve(from,msg.sender,currentAllowance - amount) (contracts/SharesERC20.sol#103)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-3

Baal.submitProposal(bytes,uint32,uint256,string) (contracts/Baal.sol#368-431) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired) (contracts/Baal.sol#374-378)
Baal.sponsorProposal(uint32) (contracts/Baal.sol#435-461) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired) (contracts/Baal.sol#440-444)
Baal.processProposal(uint32,bytes) (contracts/Baal.sol#538-596) uses timestamp for comparisons
	Dangerous comparisons:
	- prop.expiration != 0 && prop.expiration < block.timestamp (contracts/Baal.sol#570)
Baal.cancelProposal(uint32) (contracts/Baal.sol#616-628) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(msg.sender == prop.sponsor || getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable) (contracts/Baal.sol#619-625)
Baal.state(uint32) (contracts/Baal.sol#907-941) uses timestamp for comparisons
	Dangerous comparisons:
	- prop.id == 0 (contracts/Baal.sol#909)
	- prop.votingStarts == 0 (contracts/Baal.sol#917)
	- block.timestamp <= prop.votingEnds (contracts/Baal.sol#921)
	- block.timestamp <= prop.graceEnds (contracts/Baal.sol#925)
	- prop.noVotes >= prop.yesVotes (contracts/Baal.sol#929)
Baal.getPriorVotes(address,uint256) (contracts/Baal.sol#971-1004) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(timeStamp < block.timestamp,!determined) (contracts/Baal.sol#976)
	- sharesToken.getCheckpoint(account,nCheckpoints - 1).fromTimeStamp <= timeStamp (contracts/Baal.sol#983-985)
	- sharesToken.getCheckpoint(account,0).fromTimeStamp > timeStamp (contracts/Baal.sol#987)
	- cp.fromTimeStamp == timeStamp (contracts/Baal.sol#998)
	- cp.fromTimeStamp < timeStamp (contracts/Baal.sol#999)
Loot.permit(address,address,uint256,uint256,bytes) (contracts/LootERC20.sol#103-142) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(block.timestamp <= deadline,expired) (contracts/LootERC20.sol#138)
Shares.permit(address,address,uint256,uint256,bytes) (contracts/SharesERC20.sol#146-185) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(block.timestamp <= deadline,expired) (contracts/SharesERC20.sol#181)
Shares.delegateBySig(address,uint256,uint256,bytes) (contracts/SharesERC20.sol#223-254) uses timestamp for comparisons
	Dangerous comparisons:
	- require(bool,string)(deadline == 0 || deadline < block.timestamp,expired) (contracts/SharesERC20.sol#251)
Shares._writeCheckpoint(address,uint256,uint256,uint256) (contracts/SharesERC20.sol#314-339) uses timestamp for comparisons
	Dangerous comparisons:
	- nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp (contracts/SharesERC20.sol#324-326)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#block-timestamp

GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#240-304) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#273-275)
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#281-284)
GnosisSafe.getChainId() (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#340-347) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#343-345)
Executor.execute(address,uint256,bytes,Enum.Operation,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#8-26) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#17-19)
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#22-24)
FallbackManager.internalSetFallbackHandler(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#14-20) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#17-19)
FallbackManager.fallback() (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#32-52) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#35-51)
GuardManager.setGuard(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#34-41) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#37-39)
GuardManager.getGuard() (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#43-49) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#46-48)
ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#80-101) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#88-100)
ModuleManager.getModulesPaginated(address,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#114-132) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#129-131)
SecuredTokenTransfer.transferToken(address,address,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#11-34) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#19-33)
SignatureDecoder.signatureSplit(bytes,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#11-35) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#24-34)
StorageAccessible.getStorageAt(uint256,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#13-23) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#17-20)
StorageAccessible.simulateAndRevert(address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#36-46) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#38-45)
CompatibilityFallbackHandler.simulate(address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#87-143) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#95-142)
MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#29-64)
GnosisSafeProxy.fallback() (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#26-43) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#28-42)
GnosisSafeProxyFactory.createProxy(address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#15-25) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#19-23)
GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#42-55) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#51-53)
GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#61-75) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#69-73)
ModuleProxyFactory.createProxy(address,bytes32) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#19-34) uses assembly
	- INLINE ASM (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#30-32)
AddressUpgradeable.verifyCallResult(bool,bytes,string) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#174-194) uses assembly
	- INLINE ASM (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#186-189)
Address.verifyCallResult(bool,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#201-221) uses assembly
	- INLINE ASM (node_modules/@openzeppelin/contracts/utils/Address.sol#213-216)
ECDSA.tryRecover(bytes32,bytes) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#57-88) uses assembly
	- INLINE ASM (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#68-72)
	- INLINE ASM (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#80-83)
CloneFactory.createClone(address) (contracts/Baal.sol#53-68) uses assembly
	- INLINE ASM (contracts/Baal.sol#55-67)
console._sendLogPayload(bytes) (node_modules/hardhat/console.sol#7-14) uses assembly
	- INLINE ASM (node_modules/hardhat/console.sol#10-13)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#assembly-usage

Different versions of Solidity are used:
	- Version used: ['>=0.4.22<0.9.0', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1', '^0.8.2', '^0.8.7']
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#4)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#4)
	- >=0.8.0 (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#2)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#4)
	- >=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#2)
	- ^0.8.0 (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#4)
	- ^0.8.2 (node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#4)
	- ^0.8.1 (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/access/Ownable.sol#4)
	- ^0.8.2 (node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#4)
	- ^0.8.1 (node_modules/@openzeppelin/contracts/utils/Address.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/utils/Context.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/utils/Strings.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#4)
	- ^0.8.0 (node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#4)
	- >=0.8.0 (contracts/Baal.sol#10)
	- >=0.8.0 (contracts/LootERC20.sol#1)
	- >=0.8.0 (contracts/SharesERC20.sol#1)
	- ^0.8.7 (contracts/fixtures/GnosisImports.sol#2)
	- >=0.8.0 (contracts/interfaces/IBaal.sol#2)
	- >=0.8.0 (contracts/mock/MockBaal.sol#2)
	- >=0.8.0 (contracts/tools/TributeMinion.sol#2)
	- >=0.4.22<0.9.0 (node_modules/hardhat/console.sol#2)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#different-pragma-directives-are-used

Pragma version>=0.8.0 (contracts/mock/TestAvatar.sol#2) allows old versions
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#incorrect-versions-of-solidity

Pragma version>=0.8.0 (contracts/tools/Poster.sol#14) allows old versions
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#incorrect-versions-of-solidity

Pragma version>=0.8.0 (contracts/mock/TestERC20.sol#2) allows old versions
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#incorrect-versions-of-solidity

Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#4) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#4) is too complex
Pragma version>=0.8.0 (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#2) allows old versions
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#2) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#4) is too complex
Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#2) is too complex
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#4) allows old versions
Pragma version^0.8.2 (node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#4) allows old versions
Pragma version^0.8.1 (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/access/Ownable.sol#4) allows old versions
Pragma version^0.8.2 (node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#4) allows old versions
Pragma version^0.8.1 (node_modules/@openzeppelin/contracts/utils/Address.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/Context.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/Strings.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#4) allows old versions
Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#4) allows old versions
Pragma version>=0.8.0 (contracts/Baal.sol#10) allows old versions
Pragma version>=0.8.0 (contracts/LootERC20.sol#1) allows old versions
Pragma version>=0.8.0 (contracts/SharesERC20.sol#1) allows old versions
Pragma version>=0.8.0 (contracts/interfaces/IBaal.sol#2) allows old versions
Pragma version>=0.8.0 (contracts/mock/MockBaal.sol#2) allows old versions
Pragma version>=0.8.0 (contracts/tools/TributeMinion.sol#2) allows old versions
Pragma version>=0.4.22<0.9.0 (node_modules/hardhat/console.sol#2) is too complex
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#incorrect-versions-of-solidity

Low level call in TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8) (contracts/mock/TestAvatar.sol#32-41):
	- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#39)
	- (success,None) = to.call{value: value}(data) (contracts/mock/TestAvatar.sol#40)
Low level call in TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8) (contracts/mock/TestAvatar.sol#43-52):
	- (success,None) = to.delegatecall(data) (contracts/mock/TestAvatar.sol#50)
	- (success,returnData) = to.call{value: value}(data) (contracts/mock/TestAvatar.sol#51)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#low-level-calls

Low level call in ModuleProxyFactory.deployModule(address,bytes,uint256) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#36-49):
	- (success) = proxy.call(initializer) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#45)
Low level call in AddressUpgradeable.sendValue(address,uint256) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#60-65):
	- (success) = recipient.call{value: amount}() (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#63)
Low level call in AddressUpgradeable.functionCallWithValue(address,bytes,uint256,string) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#128-139):
	- (success,returndata) = target.call{value: value}(data) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#137)
Low level call in AddressUpgradeable.functionStaticCall(address,bytes,string) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#157-166):
	- (success,returndata) = target.staticcall(data) (node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#164)
Low level call in Address.sendValue(address,uint256) (node_modules/@openzeppelin/contracts/utils/Address.sol#60-65):
	- (success) = recipient.call{value: amount}() (node_modules/@openzeppelin/contracts/utils/Address.sol#63)
Low level call in Address.functionCallWithValue(address,bytes,uint256,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#128-139):
	- (success,returndata) = target.call{value: value}(data) (node_modules/@openzeppelin/contracts/utils/Address.sol#137)
Low level call in Address.functionStaticCall(address,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#157-166):
	- (success,returndata) = target.staticcall(data) (node_modules/@openzeppelin/contracts/utils/Address.sol#164)
Low level call in Address.functionDelegateCall(address,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#184-193):
	- (success,returndata) = target.delegatecall(data) (node_modules/@openzeppelin/contracts/utils/Address.sol#191)
Low level call in Baal.submitProposal(bytes,uint32,uint256,string) (contracts/Baal.sol#368-431):
	- (_success) = target.call{value: msg.value}() (contracts/Baal.sol#386)
Low level call in Baal.executeAsBaal(address,uint256,bytes) (contracts/Baal.sol#636-643):
	- (success) = _to.call{value: _value}(_data) (contracts/Baal.sol#641)
Low level call in Baal._ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#674-712):
	- (balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(target))) (contracts/Baal.sol#693-695)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#low-level-calls

BaseGuard (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#8-38) should inherit from Guard (node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#7-23)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#missing-inheritance

Parameter TestAvatar.enableModule(address)._module (contracts/mock/TestAvatar.sol#16) is not in mixedCase
Parameter TestAvatar.isModuleEnabled(address)._module (contracts/mock/TestAvatar.sol#24) is not in mixedCase
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#conformance-to-solidity-naming-conventions

Parameter GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._owners (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#76) is not in mixedCase
Parameter GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._threshold (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#77) is not in mixedCase
Parameter GnosisSafe.encodeTransactionData(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#375) is not in mixedCase
Parameter GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#418) is not in mixedCase
Parameter OwnerManager.setupOwners(address[],uint256)._owners (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#22) is not in mixedCase
Parameter OwnerManager.setupOwners(address[],uint256)._threshold (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#22) is not in mixedCase
Parameter OwnerManager.addOwnerWithThreshold(address,uint256)._threshold (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#51) is not in mixedCase
Parameter OwnerManager.removeOwner(address,address,uint256)._threshold (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#73) is not in mixedCase
Parameter OwnerManager.changeThreshold(uint256)._threshold (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#117) is not in mixedCase
Parameter SignMessageLib.signMessage(bytes)._data (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#20) is not in mixedCase
Parameter CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._data (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#28) is not in mixedCase
Parameter CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._signature (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#28) is not in mixedCase
Parameter CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._dataHash (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#66) is not in mixedCase
Parameter CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._signature (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#66) is not in mixedCase
Parameter GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)._singleton (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#43) is not in mixedCase
Parameter GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)._singleton (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#62) is not in mixedCase
Parameter GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)._singleton (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#83) is not in mixedCase
Parameter GnosisSafeProxyFactory.calculateCreateProxyWithNonceAddress(address,bytes,uint256)._singleton (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#100) is not in mixedCase
Parameter Module.setAvatar(address)._avatar (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#23) is not in mixedCase
Parameter Module.setTarget(address)._target (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#31) is not in mixedCase
Parameter Guardable.setGuard(address)._guard (node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#19) is not in mixedCase
Function OwnableUpgradeable.__Ownable_init() (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#29-31) is not in mixedCase
Function OwnableUpgradeable.__Ownable_init_unchained() (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#33-35) is not in mixedCase
Variable OwnableUpgradeable.__gap (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#94) is not in mixedCase
Function ContextUpgradeable.__Context_init() (node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#18-19) is not in mixedCase
Function ContextUpgradeable.__Context_init_unchained() (node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#21-22) is not in mixedCase
Variable ContextUpgradeable.__gap (node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#36) is not in mixedCase
Parameter Baal.encodeMultisend(bytes[],address)._calls (contracts/Baal.sol#268) is not in mixedCase
Parameter Baal.encodeMultisend(bytes[],address)._target (contracts/Baal.sol#268) is not in mixedCase
Parameter Baal.setUp(bytes)._initializationParams (contracts/Baal.sol#292) is not in mixedCase
Parameter Baal.executeAsBaal(address,uint256,bytes)._to (contracts/Baal.sol#637) is not in mixedCase
Parameter Baal.executeAsBaal(address,uint256,bytes)._value (contracts/Baal.sol#638) is not in mixedCase
Parameter Baal.executeAsBaal(address,uint256,bytes)._data (contracts/Baal.sol#639) is not in mixedCase
Parameter Baal.setShamans(address[],uint256[])._shamans (contracts/Baal.sol#721) is not in mixedCase
Parameter Baal.setShamans(address[],uint256[])._permissions (contracts/Baal.sol#722) is not in mixedCase
Parameter Baal.setGovernanceConfig(bytes)._governanceConfig (contracts/Baal.sol#869) is not in mixedCase
Parameter Baal.hashOperation(bytes)._transactions (contracts/Baal.sol#1055) is not in mixedCase
Parameter BaalSummoner.encodeMultisend(bytes[],address)._calls (contracts/Baal.sol#1146) is not in mixedCase
Parameter BaalSummoner.encodeMultisend(bytes[],address)._target (contracts/Baal.sol#1146) is not in mixedCase
Parameter BaalSummoner.summonBaal(bytes,bytes[],uint256)._saltNonce (contracts/Baal.sol#1171) is not in mixedCase
Parameter BaalSummoner.deployAndSetupSafe(address,uint256)._moduleAddr (contracts/Baal.sol#1214) is not in mixedCase
Parameter BaalSummoner.deployAndSetupSafe(address,uint256)._saltNonce (contracts/Baal.sol#1214) is not in mixedCase
Parameter BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)._saltNonce (contracts/Baal.sol#1264) is not in mixedCase
Parameter MockBaal.mintLoot(address,uint256)._to (contracts/mock/MockBaal.sol#26) is not in mixedCase
Parameter MockBaal.mintLoot(address,uint256)._amount (contracts/mock/MockBaal.sol#26) is not in mixedCase
Parameter MockBaal.burnLoot(address,uint256)._from (contracts/mock/MockBaal.sol#30) is not in mixedCase
Parameter MockBaal.burnLoot(address,uint256)._amount (contracts/mock/MockBaal.sol#30) is not in mixedCase
Parameter TributeMinion.releaseEscrow(address,uint32)._baal (contracts/tools/TributeMinion.sol#125) is not in mixedCase
Parameter TributeMinion.releaseEscrow(address,uint32)._proposalId (contracts/tools/TributeMinion.sol#125) is not in mixedCase
Contract console (node_modules/hardhat/console.sol#4-1532) is not in CapWords
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#conformance-to-solidity-naming-conventions

Redundant expression "targetContract (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#91)" inCompatibilityFallbackHandler (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#10-144)
Redundant expression "calldataPayload (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#92)" inCompatibilityFallbackHandler (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#10-144)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#redundant-statements

Reentrancy in GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#111-194):
	External calls:
	- payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#184)
		- require(bool,string)(receiver.send(payment),GS011) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#208)
	Event emitted after the call(s):
	- ExecutionFailure(txHash,payment) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#187)
	- ExecutionSuccess(txHash,payment) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#186)
Reentrancy in GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#75-97):
	External calls:
	- handlePayment(payment,0,1,paymentToken,paymentReceiver) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#94)
		- require(bool,string)(receiver.send(payment),GS011) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#208)
	Event emitted after the call(s):
	- SafeSetup(msg.sender,_owners,_threshold,to,fallbackHandler) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#96)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-4

GnosisSafeProxy.fallback() (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#26-43) uses literals with too many digits:
	- calldataload(uint256)(0) == 0xa619486e00000000000000000000000000000000000000000000000000000000 (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#31-34)
CloneFactory.createClone(address) (contracts/Baal.sol#53-68) uses literals with too many digits:
	- mstore(uint256,uint256)(clone_createClone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000) (contracts/Baal.sol#57-60)
CloneFactory.createClone(address) (contracts/Baal.sol#53-68) uses literals with too many digits:
	- mstore(uint256,uint256)(clone_createClone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000) (contracts/Baal.sol#62-65)
console.slitherConstructorConstantVariables() (node_modules/hardhat/console.sol#4-1532) uses literals with too many digits:
	- CONSOLE_ADDRESS = address(0x000000000000000000636F6e736F6c652e6c6f67) (node_modules/hardhat/console.sol#5)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#too-many-digits

CompatibilityFallbackHandler (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#10-144) does not implement functions:
	- DefaultCallbackHandler.onERC1155BatchReceived(address,address,uint256[],uint256[],bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#25-33)
	- DefaultCallbackHandler.onERC1155Received(address,address,uint256,uint256,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#15-23)
	- DefaultCallbackHandler.onERC721Received(address,address,uint256,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#35-42)
	- DefaultCallbackHandler.supportsInterface(bytes4) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#55-60)
	- DefaultCallbackHandler.tokensReceived(address,address,address,uint256,bytes,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#44-53)
BaseGuard (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#8-38) does not implement functions:
	- BaseGuard.checkAfterExecution(bytes32,bool) (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#37)
	- BaseGuard.checkTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes,address) (node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#23-35)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#unimplemented-functions

Singleton.singleton (node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#10) is never used in GnosisSafe (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#19-422)
GnosisSafe._deprecatedDomainSeparator (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#52) is never used in GnosisSafe (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#19-422)
GnosisSafeStorage.singleton (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#8) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.modules (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#10) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.owners (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#12) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.ownerCount (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#13) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.threshold (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#14) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.nonce (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#17) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.domainSeparator (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#18) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
GnosisSafeStorage.approvedHashes (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#20) is never used in SignMessageLib (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#9-34)
CompatibilityFallbackHandler.SIMULATE_SELECTOR (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#16) is never used in CompatibilityFallbackHandler (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#10-144)
OwnableUpgradeable.__gap (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#94) is never used in Baal (contracts/Baal.sol#73-1090)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#unused-state-variable

GnosisSafe._deprecatedDomainSeparator (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#52) should be constant
GnosisSafeStorage.domainSeparator (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#18) should be constant
GnosisSafeStorage.nonce (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#17) should be constant
GnosisSafeStorage.ownerCount (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#13) should be constant
GnosisSafeStorage.singleton (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#8) should be constant
GnosisSafeStorage.threshold (node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#14) should be constant
Singleton.singleton (node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#10) should be constant
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#state-variables-that-could-be-declared-constant

execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) should be declared external:
	- GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#111-194)
getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256) should be declared external:
	- GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#408-421)
setFallbackHandler(address) should be declared external:
	- FallbackManager.setFallbackHandler(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#26-29)
enableModule(address) should be declared external:
	- ModuleManager.enableModule(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#32-40)
disableModule(address,address) should be declared external:
	- ModuleManager.disableModule(address,address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#47-54)
execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) should be declared external:
	- ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#80-101)
isModuleEnabled(address) should be declared external:
	- ModuleManager.isModuleEnabled(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#105-107)
addOwnerWithThreshold(address,uint256) should be declared external:
	- OwnerManager.addOwnerWithThreshold(address,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#51-62)
removeOwner(address,address,uint256) should be declared external:
	- OwnerManager.removeOwner(address,address,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#70-86)
swapOwner(address,address,address) should be declared external:
	- OwnerManager.swapOwner(address,address,address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#94-111)
getThreshold() should be declared external:
	- OwnerManager.getThreshold() (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#126-128)
isOwner(address) should be declared external:
	- OwnerManager.isOwner(address) (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#130-132)
getOwners() should be declared external:
	- OwnerManager.getOwners() (node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#136-148)
getStorageAt(uint256,uint256) should be declared external:
	- StorageAccessible.getStorageAt(uint256,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#13-23)
isValidSignature(bytes,bytes) should be declared external:
	- CompatibilityFallbackHandler.isValidSignature(bytes,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#28-38)
	- ISignatureValidator.isValidSignature(bytes,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#19)
getMessageHash(bytes) should be declared external:
	- CompatibilityFallbackHandler.getMessageHash(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#43-45)
multiSend(bytes) should be declared external:
	- MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65)
createProxy(address,bytes) should be declared external:
	- GnosisSafeProxyFactory.createProxy(address,bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#15-25)
proxyRuntimeCode() should be declared external:
	- GnosisSafeProxyFactory.proxyRuntimeCode() (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#28-30)
proxyCreationCode() should be declared external:
	- GnosisSafeProxyFactory.proxyCreationCode() (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#33-35)
createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback) should be declared external:
	- GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback) (node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#82-91)
setAvatar(address) should be declared external:
	- Module.setAvatar(address) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#23-27)
setTarget(address) should be declared external:
	- Module.setTarget(address) (node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#31-35)
setUp(bytes) should be declared external:
	- Baal.setUp(bytes) (contracts/Baal.sol#292-359)
	- FactoryFriendly.setUp(bytes) (node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#9)
deployModule(address,bytes,uint256) should be declared external:
	- ModuleProxyFactory.deployModule(address,bytes,uint256) (node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#36-49)
renounceOwnership() should be declared external:
	- OwnableUpgradeable.renounceOwnership() (node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#66-68)
renounceOwnership() should be declared external:
	- Ownable.renounceOwnership() (node_modules/@openzeppelin/contracts/access/Ownable.sol#61-63)
transferOwnership(address) should be declared external:
	- Ownable.transferOwnership(address) (node_modules/@openzeppelin/contracts/access/Ownable.sol#69-72)
name() should be declared external:
	- ERC20.name() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#62-64)
	- Loot.name() (contracts/LootERC20.sol#54-56)
	- Shares.name() (contracts/SharesERC20.sol#80-82)
symbol() should be declared external:
	- ERC20.symbol() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#70-72)
	- Loot.symbol() (contracts/LootERC20.sol#59-61)
	- Shares.symbol() (contracts/SharesERC20.sol#85-87)
decimals() should be declared external:
	- ERC20.decimals() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#87-89)
transfer(address,uint256) should be declared external:
	- ERC20.transfer(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#113-117)
approve(address,uint256) should be declared external:
	- ERC20.approve(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#136-140)
transferFrom(address,address,uint256) should be declared external:
	- ERC20.transferFrom(address,address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#158-167)
	- Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#68-81)
	- Shares.transferFrom(address,address,uint256) (contracts/SharesERC20.sol#94-107)
increaseAllowance(address,uint256) should be declared external:
	- ERC20.increaseAllowance(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#181-185)
decreaseAllowance(address,uint256) should be declared external:
	- ERC20.decreaseAllowance(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#201-210)
encodeMultisend(bytes[],address) should be declared external:
	- Baal.encodeMultisend(bytes[],address) (contracts/Baal.sol#268-288)
Reference: https://github.com/crytic/slither/wiki/Detector-Documentation#public-function-that-could-be-declared-external
Summary
 - [arbitrary-send](#arbitrary-send) (1 results) (High)
 - [controlled-delegatecall](#controlled-delegatecall) (2 results) (High)
 - [name-reused](#name-reused) (3 results) (High)
 - [shadowing-state](#shadowing-state) (4 results) (High)
 - [incorrect-equality](#incorrect-equality) (5 results) (Medium)
 - [locked-ether](#locked-ether) (2 results) (Medium)
 - [reentrancy-no-eth](#reentrancy-no-eth) (1 results) (Medium)
 - [uninitialized-local](#uninitialized-local) (1 results) (Medium)
 - [unused-return](#unused-return) (1 results) (Medium)
 - [missing-zero-check](#missing-zero-check) (14 results) (Low)
 - [calls-loop](#calls-loop) (6 results) (Low)
 - [variable-scope](#variable-scope) (1 results) (Low)
 - [reentrancy-benign](#reentrancy-benign) (7 results) (Low)
 - [reentrancy-events](#reentrancy-events) (12 results) (Low)
 - [timestamp](#timestamp) (10 results) (Low)
 - [assembly](#assembly) (25 results) (Informational)
 - [pragma](#pragma) (1 results) (Informational)
 - [solc-version](#solc-version) (58 results) (Informational)
 - [low-level-calls](#low-level-calls) (13 results) (Informational)
 - [missing-inheritance](#missing-inheritance) (1 results) (Informational)
 - [naming-convention](#naming-convention) (52 results) (Informational)
 - [redundant-statements](#redundant-statements) (2 results) (Informational)
 - [reentrancy-unlimited-gas](#reentrancy-unlimited-gas) (2 results) (Informational)
 - [too-many-digits](#too-many-digits) (4 results) (Informational)
 - [unimplemented-functions](#unimplemented-functions) (2 results) (Informational)
 - [unused-state](#unused-state) (12 results) (Informational)
 - [constable-states](#constable-states) (7 results) (Optimization)
 - [external-function](#external-function) (37 results) (Optimization)
## arbitrary-send
Impact: High
Confidence: Medium
 - [ ] ID-0
[GnosisSafe.handlePayment(uint256,uint256,uint256,address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L196-L213) sends eth to arbitrary user
	Dangerous calls:
	- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L196-L213


## controlled-delegatecall
Impact: High
Confidence: Medium
 - [ ] ID-1
[TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L32-L41) uses delegatecall to a input-controlled function id
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L39)

./contracts/mock/TestAvatar.sol#L32-L41


 - [ ] ID-2
[TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L43-L52) uses delegatecall to a input-controlled function id
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L50)

./contracts/mock/TestAvatar.sol#L43-L52


## name-reused
Impact: High
Confidence: High
 - [ ] ID-3
IERC165 is re-used:
	- [IERC165](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L5-L15)
	- [IERC165](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L15-L25)

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L5-L15


 - [ ] ID-4
Initializable is re-used:
	- [Initializable](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L57-L138)
	- [Initializable](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L57-L138)

./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L57-L138


 - [ ] ID-5
IERC20 is re-used:
	- [IERC20](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L9-L82)
	- [IERC20](./contracts/tools/TributeMinion.sol#L7-L9)

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L9-L82


## shadowing-state
Impact: High
Confidence: High
 - [ ] ID-6
[Shares._name](./contracts/SharesERC20.sol#L24) shadows:
	- [ERC20._name](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L42)

./contracts/SharesERC20.sol#L24


 - [ ] ID-7
[Shares._symbol](./contracts/SharesERC20.sol#L25) shadows:
	- [ERC20._symbol](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L43)

./contracts/SharesERC20.sol#L25


 - [ ] ID-8
[Loot._symbol](./contracts/LootERC20.sol#L17) shadows:
	- [ERC20._symbol](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L43)

./contracts/LootERC20.sol#L17


 - [ ] ID-9
[Loot._name](./contracts/LootERC20.sol#L16) shadows:
	- [ERC20._name](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L42)

./contracts/LootERC20.sol#L16


## incorrect-equality
Impact: Medium
Confidence: High
 - [ ] ID-10
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L971-L1004) uses a dangerous strict equality:
	- [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L998)

./contracts/Baal.sol#L971-L1004


 - [ ] ID-11
[Baal.state(uint32)](./contracts/Baal.sol#L907-L941) uses a dangerous strict equality:
	- [prop.id == 0](./contracts/Baal.sol#L909)

./contracts/Baal.sol#L907-L941


 - [ ] ID-12
[Baal._safeTransfer(address,address,uint256)](./contracts/Baal.sol#L1074-L1089) uses a dangerous strict equality:
	- [require(bool,string)(success && (data.length == 0 || abi.decode(data,(bool))),transfer failed)](./contracts/Baal.sol#L1085-L1088)

./contracts/Baal.sol#L1074-L1089


 - [ ] ID-13
[Baal.state(uint32)](./contracts/Baal.sol#L907-L941) uses a dangerous strict equality:
	- [prop.votingStarts == 0](./contracts/Baal.sol#L917)

./contracts/Baal.sol#L907-L941


 - [ ] ID-14
[Shares._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/SharesERC20.sol#L314-L339) uses a dangerous strict equality:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/SharesERC20.sol#L324-L326)

./contracts/SharesERC20.sol#L314-L339


## locked-ether
Impact: Medium
Confidence: High
 - [ ] ID-15
Contract locking ether found:
	Contract [MultiSend](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66) has payable functions:
	 - [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66


 - [ ] ID-16
Contract locking ether found:
	Contract [GnosisSafeProxy](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44) has payable functions:
	 - [GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44


## reentrancy-no-eth
Impact: Medium
Confidence: Medium
 - [ ] ID-17
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L538-L596):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L589)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [prop.status[3] = true](./contracts/Baal.sol#L591)

./contracts/Baal.sol#L538-L596


## uninitialized-local
Impact: Medium
Confidence: Medium
 - [ ] ID-18
[Baal._ragequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L692) is a local variable never initialized

./contracts/Baal.sol#L692


## unused-return
Impact: Medium
Confidence: Medium
 - [ ] ID-19
[TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123) ignores return value by [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)

./contracts/tools/TributeMinion.sol#L96-L123


## missing-zero-check
Impact: Low
Confidence: Medium
 - [ ] ID-20
[TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8).to](./contracts/mock/TestAvatar.sol#L33) lacks a zero-check on :
		- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L39)
		- [(success,None) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L40)

./contracts/mock/TestAvatar.sol#L33


 - [ ] ID-21
[TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8).to](./contracts/mock/TestAvatar.sol#L44) lacks a zero-check on :
		- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L50)
		- [(success,returnData) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L51)

./contracts/mock/TestAvatar.sol#L44


 - [ ] ID-22
[TestAvatar.enableModule(address)._module](./contracts/mock/TestAvatar.sol#L16) lacks a zero-check on :
		- [module = _module](./contracts/mock/TestAvatar.sol#L17)

./contracts/mock/TestAvatar.sol#L16


 - [ ] ID-23
[Baal.setUp(bytes)._multisendLibrary](./contracts/Baal.sol#L302) lacks a zero-check on :
		- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L326)

./contracts/Baal.sol#L302


 - [ ] ID-24
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisSingleton](./contracts/Baal.sol#L1125) lacks a zero-check on :
		- [gnosisSingleton = _gnosisSingleton](./contracts/Baal.sol#L1134)

./contracts/Baal.sol#L1125


 - [ ] ID-25
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._lootSingleton](./contracts/Baal.sol#L1130) lacks a zero-check on :
		- [lootSingleton = _lootSingleton](./contracts/Baal.sol#L1141)

./contracts/Baal.sol#L1130


 - [ ] ID-26
[Baal.setUp(bytes)._avatar](./contracts/Baal.sol#L303) lacks a zero-check on :
		- [avatar = _avatar](./contracts/Baal.sol#L314)
		- [target = _avatar](./contracts/Baal.sol#L315)

./contracts/Baal.sol#L303


 - [ ] ID-27
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._template](./contracts/Baal.sol#L1124) lacks a zero-check on :
		- [template = _template](./contracts/Baal.sol#L1133)

./contracts/Baal.sol#L1124


 - [ ] ID-28
[Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) lacks a zero-check on :
		- [avatar = _avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L25)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-29
[Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) lacks a zero-check on :
		- [target = _target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L33)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-30
[Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L637) lacks a zero-check on :
		- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L641)

./contracts/Baal.sol#L637


 - [ ] ID-31
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisMultisendLibrary](./contracts/Baal.sol#L1127) lacks a zero-check on :
		- [gnosisMultisendLibrary = _gnosisMultisendLibrary](./contracts/Baal.sol#L1136)

./contracts/Baal.sol#L1127


 - [ ] ID-32
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._sharesSingleton](./contracts/Baal.sol#L1131) lacks a zero-check on :
		- [sharesSingleton = _sharesSingleton](./contracts/Baal.sol#L1142)

./contracts/Baal.sol#L1131


 - [ ] ID-33
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisFallbackLibrary](./contracts/Baal.sol#L1126) lacks a zero-check on :
		- [gnosisFallbackLibrary = _gnosisFallbackLibrary](./contracts/Baal.sol#L1135)

./contracts/Baal.sol#L1126


## calls-loop
Impact: Low
Confidence: Medium
 - [ ] ID-34
[Baal._mintShares(address,uint256)](./contracts/Baal.sol#L803-L805) has external calls inside a loop: [sharesToken.mint(to,shares)](./contracts/Baal.sol#L804)

./contracts/Baal.sol#L803-L805


 - [ ] ID-35
[Baal._mintLoot(address,uint256)](./contracts/Baal.sol#L843-L845) has external calls inside a loop: [lootToken.mint(to,loot)](./contracts/Baal.sol#L844)

./contracts/Baal.sol#L843-L845


 - [ ] ID-36
[Baal._burnShares(address,uint256)](./contracts/Baal.sol#L823-L825) has external calls inside a loop: [sharesToken.burn(from,shares)](./contracts/Baal.sol#L824)

./contracts/Baal.sol#L823-L825


 - [ ] ID-37
[Baal._burnLoot(address,uint256)](./contracts/Baal.sol#L863-L865) has external calls inside a loop: [lootToken.burn(from,loot)](./contracts/Baal.sol#L864)

./contracts/Baal.sol#L863-L865


 - [ ] ID-38
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L971-L1004) has external calls inside a loop: [cp = sharesToken.getCheckpoint(account,center)](./contracts/Baal.sol#L994-L997)

./contracts/Baal.sol#L971-L1004


 - [ ] ID-39
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) has external calls inside a loop: [require(bool,string)(ISignatureValidator(currentOwner).isValidSignature(data,contractSignature) == EIP1271_MAGIC_VALUE,GS024)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L285)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


## variable-scope
Impact: Low
Confidence: High
 - [ ] ID-40
Variable '[ECDSA.tryRecover(bytes32,bytes).r](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62)' in [ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88) potentially used before declaration: [r = mload(uint256)(signature + 0x20)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L81)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62


## reentrancy-benign
Impact: Low
Confidence: Medium
 - [ ] ID-41
Reentrancy in [Shares._beforeTokenTransfer(address,address,uint256)](./contracts/SharesERC20.sol#L192-L210):
	External calls:
	- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L198-L203)
	State variables written after the call(s):
	- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L209)
		- [checkpoints[delegatee][nCheckpoints] = Checkpoint(timeStamp,newVotes)](./contracts/SharesERC20.sol#L330-L333)
	- [delegates[to] = to](./contracts/SharesERC20.sol#L206)
	- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L209)
		- [numCheckpoints[delegatee] = nCheckpoints + 1](./contracts/SharesERC20.sol#L334)

./contracts/SharesERC20.sol#L192-L210


 - [ ] ID-42
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L292-L359):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L318-L321)
	State variables written after the call(s):
	- [sharesToken = IBaalToken(createClone(_sharesSingleton))](./contracts/Baal.sol#L323)

./contracts/Baal.sol#L292-L359


 - [ ] ID-43
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L292-L359):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L318-L321)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L324)
	State variables written after the call(s):
	- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L326)

./contracts/Baal.sol#L292-L359


 - [ ] ID-44
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L368-L431):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L386)
	State variables written after the call(s):
	- [latestSponsoredProposalId = proposalCount](./contracts/Baal.sol#L415)
	- [proposalCount ++](./contracts/Baal.sol#L393)
	- [proposals[proposalCount] = Proposal(proposalCount,latestSponsoredProposalId,uint32(block.timestamp),uint32(block.timestamp) + votingPeriod,uint32(block.timestamp) + votingPeriod + gracePeriod,expiration,baalGas,0,0,0,(false,false,false,false),msg.sender,proposalDataHash,details)](./contracts/Baal.sol#L394-L411)
	- [proposals[proposalCount] = Proposal(proposalCount,0,0,0,0,expiration,baalGas,0,0,0,(false,false,false,false),address(0),proposalDataHash,details)](./contracts/Baal.sol#L394-L411)

./contracts/Baal.sol#L368-L431


 - [ ] ID-45
Reentrancy in [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L94-L107):
	External calls:
	- [_transfer(from,to,amount)](./contracts/SharesERC20.sol#L99)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L198-L203)
	State variables written after the call(s):
	- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/SharesERC20.sol#L103)
		- [_allowances[owner][spender] = amount](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L318)

./contracts/SharesERC20.sol#L94-L107


 - [ ] ID-46
Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L68-L81):
	External calls:
	- [_transfer(from,to,amount)](./contracts/LootERC20.sol#L73)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L155-L160)
	State variables written after the call(s):
	- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L77)
		- [_allowances[owner][spender] = amount](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L318)

./contracts/LootERC20.sol#L68-L81


 - [ ] ID-47
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L292-L359):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L318-L321)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L324)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L333-L341)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [status = 1](./contracts/Baal.sol#L358)

./contracts/Baal.sol#L292-L359


## reentrancy-events
Impact: Low
Confidence: Medium
 - [ ] ID-48
Reentrancy in [TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123):
	External calls:
	- [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)
	Event emitted after the call(s):
	- [TributeProposal(address(baal),token,amount,msg.sender,proposalId)](./contracts/tools/TributeMinion.sol#L122)

./contracts/tools/TributeMinion.sol#L96-L123


 - [ ] ID-49
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L292-L359):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L318-L321)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L324)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L333-L341)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,_name,_symbol,totalShares(),totalLoot())](./contracts/Baal.sol#L343-L356)

./contracts/Baal.sol#L292-L359


 - [ ] ID-50
Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L68-L81):
	External calls:
	- [_transfer(from,to,amount)](./contracts/LootERC20.sol#L73)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L155-L160)
	Event emitted after the call(s):
	- [Approval(owner,spender,amount)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L319)
		- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L77)

./contracts/LootERC20.sol#L68-L81


 - [ ] ID-51
Reentrancy in [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L94-L107):
	External calls:
	- [_transfer(from,to,amount)](./contracts/SharesERC20.sol#L99)
		- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L198-L203)
	Event emitted after the call(s):
	- [Approval(owner,spender,amount)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L319)
		- [_approve(from,msg.sender,currentAllowance - amount)](./contracts/SharesERC20.sol#L103)

./contracts/SharesERC20.sol#L94-L107


 - [ ] ID-52
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L368-L431):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L386)
	Event emitted after the call(s):
	- [SubmitProposal(proposalCount,proposalDataHash,votingPeriod,proposalData,expiration,baalGas,selfSponsor,block.timestamp,details)](./contracts/Baal.sol#L418-L428)

./contracts/Baal.sol#L368-L431


 - [ ] ID-53
Reentrancy in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49):
	External calls:
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L45)
	Event emitted after the call(s):
	- [ModuleProxyCreation(proxy,masterCopy)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L48)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-54
Reentrancy in [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)](./contracts/Baal.sol#L1261-L1305):
	External calls:
	- [_baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce))](./contracts/Baal.sol#L1275)
	- [_safe = deployAndSetupSafe(address(_baal),_saltNonce)](./contracts/Baal.sol#L1277)
		- [_safe = GnosisSafe(address(gnosisSafeProxyFactory.createProxy(gnosisSingleton,abi.encodePacked(_saltNonce))))](./contracts/Baal.sol#L1216-L1223)
		- [_safe.setup(_owners,1,gnosisMultisendLibrary,_multisendAction,gnosisFallbackLibrary,address(0),0,address(address(0)))](./contracts/Baal.sol#L1247-L1256)
	- [_baal.setUp(_initializer)](./contracts/Baal.sol#L1294)
	Event emitted after the call(s):
	- [SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safe,false)](./contracts/Baal.sol#L1296-L1302)

./contracts/Baal.sol#L1261-L1305


 - [ ] ID-55
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L538-L596):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L589)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [ProcessProposal(id,prop.status[2],prop.status[3])](./contracts/Baal.sol#L595)

./contracts/Baal.sol#L538-L596


 - [ ] ID-56
Reentrancy in [Shares._beforeTokenTransfer(address,address,uint256)](./contracts/SharesERC20.sol#L192-L210):
	External calls:
	- [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.sharesPaused(),!transferable)](./contracts/SharesERC20.sol#L198-L203)
	Event emitted after the call(s):
	- [DelegateVotesChanged(delegatee,oldVotes,newVotes)](./contracts/SharesERC20.sol#L338)
		- [_moveDelegates(delegates[from],delegates[to],amount)](./contracts/SharesERC20.sol#L209)

./contracts/SharesERC20.sol#L192-L210


 - [ ] ID-57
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


 - [ ] ID-58
Reentrancy in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L674-L712):
	External calls:
	- [_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L684)
		- [lootToken.burn(from,loot)](./contracts/Baal.sol#L864)
	- [_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L689)
		- [sharesToken.burn(from,shares)](./contracts/Baal.sol#L824)
	Event emitted after the call(s):
	- [Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens)](./contracts/Baal.sol#L711)

./contracts/Baal.sol#L674-L712


 - [ ] ID-59
Reentrancy in [BaalSummoner.summonBaal(bytes,bytes[],uint256)](./contracts/Baal.sol#L1168-L1212):
	External calls:
	- [_baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce))](./contracts/Baal.sol#L1185)
	- [_baal.setUp(_initializer)](./contracts/Baal.sol#L1201)
	Event emitted after the call(s):
	- [SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safeAddr,true)](./contracts/Baal.sol#L1203-L1209)

./contracts/Baal.sol#L1168-L1212


## timestamp
Impact: Low
Confidence: Medium
 - [ ] ID-60
[Baal.cancelProposal(uint32)](./contracts/Baal.sol#L616-L628) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(msg.sender == prop.sponsor || getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable)](./contracts/Baal.sol#L619-L625)

./contracts/Baal.sol#L616-L628


 - [ ] ID-61
[Loot.permit(address,address,uint256,uint256,bytes)](./contracts/LootERC20.sol#L103-L142) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/LootERC20.sol#L138)

./contracts/LootERC20.sol#L103-L142


 - [ ] ID-62
[Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L538-L596) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.expiration != 0 && prop.expiration < block.timestamp](./contracts/Baal.sol#L570)

./contracts/Baal.sol#L538-L596


 - [ ] ID-63
[Shares.delegateBySig(address,uint256,uint256,bytes)](./contracts/SharesERC20.sol#L223-L254) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(deadline == 0 || deadline < block.timestamp,expired)](./contracts/SharesERC20.sol#L251)

./contracts/SharesERC20.sol#L223-L254


 - [ ] ID-64
[Baal.state(uint32)](./contracts/Baal.sol#L907-L941) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.id == 0](./contracts/Baal.sol#L909)
	- [prop.votingStarts == 0](./contracts/Baal.sol#L917)
	- [block.timestamp <= prop.votingEnds](./contracts/Baal.sol#L921)
	- [block.timestamp <= prop.graceEnds](./contracts/Baal.sol#L925)
	- [prop.noVotes >= prop.yesVotes](./contracts/Baal.sol#L929)

./contracts/Baal.sol#L907-L941


 - [ ] ID-65
[Shares.permit(address,address,uint256,uint256,bytes)](./contracts/SharesERC20.sol#L146-L185) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/SharesERC20.sol#L181)

./contracts/SharesERC20.sol#L146-L185


 - [ ] ID-66
[Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L971-L1004) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(timeStamp < block.timestamp,!determined)](./contracts/Baal.sol#L976)
	- [sharesToken.getCheckpoint(account,nCheckpoints - 1).fromTimeStamp <= timeStamp](./contracts/Baal.sol#L983-L985)
	- [sharesToken.getCheckpoint(account,0).fromTimeStamp > timeStamp](./contracts/Baal.sol#L987)
	- [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L998)
	- [cp.fromTimeStamp < timeStamp](./contracts/Baal.sol#L999)

./contracts/Baal.sol#L971-L1004


 - [ ] ID-67
[Shares._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/SharesERC20.sol#L314-L339) uses timestamp for comparisons
	Dangerous comparisons:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/SharesERC20.sol#L324-L326)

./contracts/SharesERC20.sol#L314-L339


 - [ ] ID-68
[Baal.sponsorProposal(uint32)](./contracts/Baal.sol#L435-L461) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L440-L444)

./contracts/Baal.sol#L435-L461


 - [ ] ID-69
[Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L368-L431) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L374-L378)

./contracts/Baal.sol#L368-L431


## assembly
Impact: Informational
Confidence: High
 - [ ] ID-70
[StorageAccessible.simulateAndRevert(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L38-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46


 - [ ] ID-71
[GuardManager.setGuard(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L37-L39)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41


 - [ ] ID-72
[MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L29-L64)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-73
[ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L68-L72)
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L80-L83)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88


 - [ ] ID-74
[CompatibilityFallbackHandler.simulate(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L95-L142)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143


 - [ ] ID-75
[Address.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/Address.sol#L213-L216)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221


 - [ ] ID-76
[console._sendLogPayload(bytes)](./node_modules/hardhat/console.sol#L7-L14) uses assembly
	- [INLINE ASM](./node_modules/hardhat/console.sol#L10-L13)

./node_modules/hardhat/console.sol#L7-L14


 - [ ] ID-77
[GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L19-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-78
[Executor.execute(address,uint256,bytes,Enum.Operation,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L17-L19)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L22-L24)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26


 - [ ] ID-79
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L28-L42)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


 - [ ] ID-80
[SecuredTokenTransfer.transferToken(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L19-L33)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34


 - [ ] ID-81
[FallbackManager.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L35-L51)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52


 - [ ] ID-82
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L273-L275)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L281-L284)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


 - [ ] ID-83
[GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L69-L73)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75


 - [ ] ID-84
[ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L88-L100)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-85
[ModuleManager.getModulesPaginated(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L129-L131)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132


 - [ ] ID-86
[GnosisSafe.getChainId()](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L343-L345)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347


 - [ ] ID-87
[ModuleProxyFactory.createProxy(address,bytes32)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L19-L34) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L32)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L19-L34


 - [ ] ID-88
[StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L17-L20)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-89
[AddressUpgradeable.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L186-L189)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194


 - [ ] ID-90
[CloneFactory.createClone(address)](./contracts/Baal.sol#L53-L68) uses assembly
	- [INLINE ASM](./contracts/Baal.sol#L55-L67)

./contracts/Baal.sol#L53-L68


 - [ ] ID-91
[GuardManager.getGuard()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L46-L48)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49


 - [ ] ID-92
[GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L51-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55


 - [ ] ID-93
[SignatureDecoder.signatureSplit(bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L24-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35


 - [ ] ID-94
[FallbackManager.internalSetFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L17-L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20


## pragma
Impact: Informational
Confidence: High
 - [ ] ID-95
Different versions of Solidity are used:
	- Version used: ['>=0.4.22<0.9.0', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1', '^0.8.2', '^0.8.7']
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
	- [^0.8.2](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4)
	- [^0.8.1](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4)
	- [^0.8.2](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4)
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
	- [>=0.8.0](./contracts/interfaces/IBaal.sol#L2)
	- [>=0.8.0](./contracts/mock/MockBaal.sol#L2)
	- [>=0.8.0](./contracts/tools/TributeMinion.sol#L2)
	- [>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


## solc-version
Impact: Informational
Confidence: High
 - [ ] ID-96
Pragma version[>=0.8.0](./contracts/mock/TestAvatar.sol#L2) allows old versions

./contracts/mock/TestAvatar.sol#L2


 - [ ] ID-97
Pragma version[>=0.8.0](./contracts/tools/Poster.sol#L14) allows old versions

./contracts/tools/Poster.sol#L14


 - [ ] ID-98
Pragma version[>=0.8.0](./contracts/mock/TestERC20.sol#L2) allows old versions

./contracts/mock/TestERC20.sol#L2


 - [ ] ID-99
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2


 - [ ] ID-100
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4


 - [ ] ID-101
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4


 - [ ] ID-102
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4


 - [ ] ID-103
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4


 - [ ] ID-104
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2


 - [ ] ID-105
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2


 - [ ] ID-106
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2


 - [ ] ID-107
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2


 - [ ] ID-108
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2


 - [ ] ID-109
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Context.sol#L4


 - [ ] ID-110
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2


 - [ ] ID-111
Pragma version[^0.8.2](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4


 - [ ] ID-112
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4


 - [ ] ID-113
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2


 - [ ] ID-114
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2


 - [ ] ID-115
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2


 - [ ] ID-116
Pragma version[>=0.8.0](./contracts/tools/TributeMinion.sol#L2) allows old versions

./contracts/tools/TributeMinion.sol#L2


 - [ ] ID-117
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2


 - [ ] ID-118
Pragma version[>=0.8.0](./contracts/Baal.sol#L10) allows old versions

./contracts/Baal.sol#L10


 - [ ] ID-119
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


 - [ ] ID-120
Pragma version[>=0.8.0](./contracts/interfaces/IBaal.sol#L2) allows old versions

./contracts/interfaces/IBaal.sol#L2


 - [ ] ID-121
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Address.sol#L4


 - [ ] ID-122
Pragma version[>=0.8.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2) allows old versions

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2


 - [ ] ID-123
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4


 - [ ] ID-124
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2


 - [ ] ID-125
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2


 - [ ] ID-126
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2


 - [ ] ID-127
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2


 - [ ] ID-128
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2


 - [ ] ID-129
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4


 - [ ] ID-130
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2


 - [ ] ID-131
Pragma version[>=0.8.0](./contracts/SharesERC20.sol#L1) allows old versions

./contracts/SharesERC20.sol#L1


 - [ ] ID-132
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2


 - [ ] ID-133
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2


 - [ ] ID-134
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4


 - [ ] ID-135
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2


 - [ ] ID-136
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2


 - [ ] ID-137
Pragma version[>=0.8.0](./contracts/LootERC20.sol#L1) allows old versions

./contracts/LootERC20.sol#L1


 - [ ] ID-138
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2


 - [ ] ID-139
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4


 - [ ] ID-140
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4


 - [ ] ID-141
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2


 - [ ] ID-142
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2


 - [ ] ID-143
Pragma version[^0.8.2](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4


 - [ ] ID-144
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2


 - [ ] ID-145
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4


 - [ ] ID-146
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4


 - [ ] ID-147
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2


 - [ ] ID-148
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2


 - [ ] ID-149
Pragma version[>=0.8.0](./contracts/mock/MockBaal.sol#L2) allows old versions

./contracts/mock/MockBaal.sol#L2


 - [ ] ID-150
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4


 - [ ] ID-151
Pragma version[>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2) is too complex

./node_modules/hardhat/console.sol#L2


 - [ ] ID-152
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2


 - [ ] ID-153
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2


## low-level-calls
Impact: Informational
Confidence: High
 - [ ] ID-154
Low level call in [TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L32-L41):
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L39)
	- [(success,None) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L40)

./contracts/mock/TestAvatar.sol#L32-L41


 - [ ] ID-155
Low level call in [TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L43-L52):
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L50)
	- [(success,returnData) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L51)

./contracts/mock/TestAvatar.sol#L43-L52


 - [ ] ID-156
Low level call in [AddressUpgradeable.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L137)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139


 - [ ] ID-157
Low level call in [Baal.executeAsBaal(address,uint256,bytes)](./contracts/Baal.sol#L636-L643):
	- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L641)

./contracts/Baal.sol#L636-L643


 - [ ] ID-158
Low level call in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49):
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L45)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-159
Low level call in [AddressUpgradeable.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L63)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65


 - [ ] ID-160
Low level call in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L674-L712):
	- [(balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(target)))](./contracts/Baal.sol#L693-L695)

./contracts/Baal.sol#L674-L712


 - [ ] ID-161
Low level call in [AddressUpgradeable.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L164)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166


 - [ ] ID-162
Low level call in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L368-L431):
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L386)

./contracts/Baal.sol#L368-L431


 - [ ] ID-163
Low level call in [Address.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts/utils/Address.sol#L63)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65


 - [ ] ID-164
Low level call in [Address.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L137)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139


 - [ ] ID-165
Low level call in [Address.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L164)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166


 - [ ] ID-166
Low level call in [Address.functionDelegateCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193):
	- [(success,returndata) = target.delegatecall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L191)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193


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
Parameter [TestAvatar.isModuleEnabled(address)._module](./contracts/mock/TestAvatar.sol#L24) is not in mixedCase

./contracts/mock/TestAvatar.sol#L24


 - [ ] ID-169
Parameter [TestAvatar.enableModule(address)._module](./contracts/mock/TestAvatar.sol#L16) is not in mixedCase

./contracts/mock/TestAvatar.sol#L16


 - [ ] ID-170
Parameter [TributeMinion.releaseEscrow(address,uint32)._proposalId](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-171
Parameter [Baal.executeAsBaal(address,uint256,bytes)._data](./contracts/Baal.sol#L639) is not in mixedCase

./contracts/Baal.sol#L639


 - [ ] ID-172
Parameter [Baal.executeAsBaal(address,uint256,bytes)._value](./contracts/Baal.sol#L638) is not in mixedCase

./contracts/Baal.sol#L638


 - [ ] ID-173
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._calls](./contracts/Baal.sol#L1146) is not in mixedCase

./contracts/Baal.sol#L1146


 - [ ] ID-174
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76


 - [ ] ID-175
Parameter [Baal.hashOperation(bytes)._transactions](./contracts/Baal.sol#L1055) is not in mixedCase

./contracts/Baal.sol#L1055


 - [ ] ID-176
Parameter [GnosisSafeProxyFactory.calculateCreateProxyWithNonceAddress(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100


 - [ ] ID-177
Parameter [Baal.encodeMultisend(bytes[],address)._calls](./contracts/Baal.sol#L268) is not in mixedCase

./contracts/Baal.sol#L268


 - [ ] ID-178
Parameter [Guardable.setGuard(address)._guard](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L19) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L19


 - [ ] ID-179
Parameter [BaalSummoner.deployAndSetupSafe(address,uint256)._moduleAddr](./contracts/Baal.sol#L1214) is not in mixedCase

./contracts/Baal.sol#L1214


 - [ ] ID-180
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-181
Parameter [MockBaal.mintLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-182
Parameter [Baal.encodeMultisend(bytes[],address)._target](./contracts/Baal.sol#L268) is not in mixedCase

./contracts/Baal.sol#L268


 - [ ] ID-183
Variable [ContextUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36


 - [ ] ID-184
Parameter [OwnerManager.setupOwners(address[],uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-185
Parameter [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)._saltNonce](./contracts/Baal.sol#L1264) is not in mixedCase

./contracts/Baal.sol#L1264


 - [ ] ID-186
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77


 - [ ] ID-187
Parameter [Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-188
Parameter [OwnerManager.changeThreshold(uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117


 - [ ] ID-189
Function [OwnableUpgradeable.__Ownable_init()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31


 - [ ] ID-190
Parameter [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83


 - [ ] ID-191
Contract [console](./node_modules/hardhat/console.sol#L4-L1532) is not in CapWords

./node_modules/hardhat/console.sol#L4-L1532


 - [ ] ID-192
Parameter [MockBaal.mintLoot(address,uint256)._to](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-193
Parameter [OwnerManager.addOwnerWithThreshold(address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51


 - [ ] ID-194
Variable [OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94


 - [ ] ID-195
Parameter [OwnerManager.removeOwner(address,address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73


 - [ ] ID-196
Parameter [GnosisSafe.encodeTransactionData(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375


 - [ ] ID-197
Parameter [Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L637) is not in mixedCase

./contracts/Baal.sol#L637


 - [ ] ID-198
Parameter [GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43


 - [ ] ID-199
Parameter [BaalSummoner.deployAndSetupSafe(address,uint256)._saltNonce](./contracts/Baal.sol#L1214) is not in mixedCase

./contracts/Baal.sol#L1214


 - [ ] ID-200
Function [ContextUpgradeable.__Context_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22


 - [ ] ID-201
Parameter [Baal.setShamans(address[],uint256[])._permissions](./contracts/Baal.sol#L722) is not in mixedCase

./contracts/Baal.sol#L722


 - [ ] ID-202
Parameter [OwnerManager.setupOwners(address[],uint256)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-203
Parameter [TributeMinion.releaseEscrow(address,uint32)._baal](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-204
Parameter [BaalSummoner.summonBaal(bytes,bytes[],uint256)._saltNonce](./contracts/Baal.sol#L1171) is not in mixedCase

./contracts/Baal.sol#L1171


 - [ ] ID-205
Parameter [Baal.setGovernanceConfig(bytes)._governanceConfig](./contracts/Baal.sol#L869) is not in mixedCase

./contracts/Baal.sol#L869


 - [ ] ID-206
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._dataHash](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-207
Parameter [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418


 - [ ] ID-208
Parameter [Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-209
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-210
Function [OwnableUpgradeable.__Ownable_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35


 - [ ] ID-211
Parameter [SignMessageLib.signMessage(bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20


 - [ ] ID-212
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._target](./contracts/Baal.sol#L1146) is not in mixedCase

./contracts/Baal.sol#L1146


 - [ ] ID-213
Parameter [Baal.setShamans(address[],uint256[])._shamans](./contracts/Baal.sol#L721) is not in mixedCase

./contracts/Baal.sol#L721


 - [ ] ID-214
Parameter [Baal.setUp(bytes)._initializationParams](./contracts/Baal.sol#L292) is not in mixedCase

./contracts/Baal.sol#L292


 - [ ] ID-215
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-216
Parameter [MockBaal.burnLoot(address,uint256)._from](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-217
Function [ContextUpgradeable.__Context_init()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19


 - [ ] ID-218
Parameter [MockBaal.burnLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-219
Parameter [GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62


## redundant-statements
Impact: Informational
Confidence: High
 - [ ] ID-220
Redundant expression "[calldataPayload](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92


 - [ ] ID-221
Redundant expression "[targetContract](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91


## reentrancy-unlimited-gas
Impact: Informational
Confidence: Medium
 - [ ] ID-222
Reentrancy in [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194):
	External calls:
	- [payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L184)
		- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)
	Event emitted after the call(s):
	- [ExecutionFailure(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L187)
	- [ExecutionSuccess(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L186)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-223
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
 - [ ] ID-224
[console.slitherConstructorConstantVariables()](./node_modules/hardhat/console.sol#L4-L1532) uses literals with too many digits:
	- [CONSOLE_ADDRESS = address(0x000000000000000000636F6e736F6c652e6c6f67)](./node_modules/hardhat/console.sol#L5)

./node_modules/hardhat/console.sol#L4-L1532


 - [ ] ID-225
[CloneFactory.createClone(address)](./contracts/Baal.sol#L53-L68) uses literals with too many digits:
	- [mstore(uint256,uint256)(clone_createClone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./contracts/Baal.sol#L57-L60)

./contracts/Baal.sol#L53-L68


 - [ ] ID-226
[CloneFactory.createClone(address)](./contracts/Baal.sol#L53-L68) uses literals with too many digits:
	- [mstore(uint256,uint256)(clone_createClone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)](./contracts/Baal.sol#L62-L65)

./contracts/Baal.sol#L53-L68


 - [ ] ID-227
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses literals with too many digits:
	- [calldataload(uint256)(0) == 0xa619486e00000000000000000000000000000000000000000000000000000000](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L31-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


## unimplemented-functions
Impact: Informational
Confidence: High
 - [ ] ID-228
[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144) does not implement functions:
	- [DefaultCallbackHandler.onERC1155BatchReceived(address,address,uint256[],uint256[],bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L25-L33)
	- [DefaultCallbackHandler.onERC1155Received(address,address,uint256,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L15-L23)
	- [DefaultCallbackHandler.onERC721Received(address,address,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L35-L42)
	- [DefaultCallbackHandler.supportsInterface(bytes4)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L55-L60)
	- [DefaultCallbackHandler.tokensReceived(address,address,address,uint256,bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L44-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144


 - [ ] ID-229
[BaseGuard](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38) does not implement functions:
	- [BaseGuard.checkAfterExecution(bytes32,bool)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L37)
	- [BaseGuard.checkTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes,address)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L23-L35)

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38


## unused-state
Impact: Informational
Confidence: High
 - [ ] ID-230
[OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94) is never used in [Baal](./contracts/Baal.sol#L73-L1090)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94


 - [ ] ID-231
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


 - [ ] ID-232
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-233
[GnosisSafeStorage.owners](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12


 - [ ] ID-234
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-235
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-236
[GnosisSafeStorage.approvedHashes](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20


 - [ ] ID-237
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-238
[GnosisSafeStorage.modules](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10


 - [ ] ID-239
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-240
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-241
[CompatibilityFallbackHandler.SIMULATE_SELECTOR](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16) is never used in [CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16


## constable-states
Impact: Optimization
Confidence: High
 - [ ] ID-242
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-243
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-244
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-245
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-246
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-247
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-248
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


## external-function
Impact: Optimization
Confidence: High
 - [ ] ID-249
multiSend(bytes) should be declared external:
	- [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-250
removeOwner(address,address,uint256) should be declared external:
	- [OwnerManager.removeOwner(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86


 - [ ] ID-251
getOwners() should be declared external:
	- [OwnerManager.getOwners()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148


 - [ ] ID-252
getStorageAt(uint256,uint256) should be declared external:
	- [StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-253
execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) should be declared external:
	- [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-254
renounceOwnership() should be declared external:
	- [Ownable.renounceOwnership()](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L61-L63)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L61-L63


 - [ ] ID-255
disableModule(address,address) should be declared external:
	- [ModuleManager.disableModule(address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54


 - [ ] ID-256
swapOwner(address,address,address) should be declared external:
	- [OwnerManager.swapOwner(address,address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111


 - [ ] ID-257
transferFrom(address,address,uint256) should be declared external:
	- [ERC20.transferFrom(address,address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167)
	- [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L68-L81)
	- [Shares.transferFrom(address,address,uint256)](./contracts/SharesERC20.sol#L94-L107)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167


 - [ ] ID-258
decimals() should be declared external:
	- [ERC20.decimals()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89


 - [ ] ID-259
setUp(bytes) should be declared external:
	- [Baal.setUp(bytes)](./contracts/Baal.sol#L292-L359)
	- [FactoryFriendly.setUp(bytes)](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L9)

./contracts/Baal.sol#L292-L359


 - [ ] ID-260
getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256) should be declared external:
	- [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421


 - [ ] ID-261
getMessageHash(bytes) should be declared external:
	- [CompatibilityFallbackHandler.getMessageHash(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45


 - [ ] ID-262
decreaseAllowance(address,uint256) should be declared external:
	- [ERC20.decreaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210


 - [ ] ID-263
transfer(address,uint256) should be declared external:
	- [ERC20.transfer(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117


 - [ ] ID-264
increaseAllowance(address,uint256) should be declared external:
	- [ERC20.increaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185


 - [ ] ID-265
isModuleEnabled(address) should be declared external:
	- [ModuleManager.isModuleEnabled(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107


 - [ ] ID-266
proxyRuntimeCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyRuntimeCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30


 - [ ] ID-267
isOwner(address) should be declared external:
	- [OwnerManager.isOwner(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132


 - [ ] ID-268
setTarget(address) should be declared external:
	- [Module.setTarget(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35


 - [ ] ID-269
proxyCreationCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyCreationCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35


 - [ ] ID-270
setFallbackHandler(address) should be declared external:
	- [FallbackManager.setFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29


 - [ ] ID-271
transferOwnership(address) should be declared external:
	- [Ownable.transferOwnership(address)](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L69-L72)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L69-L72


 - [ ] ID-272
addOwnerWithThreshold(address,uint256) should be declared external:
	- [OwnerManager.addOwnerWithThreshold(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62


 - [ ] ID-273
renounceOwnership() should be declared external:
	- [OwnableUpgradeable.renounceOwnership()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L66-L68)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L66-L68


 - [ ] ID-274
execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) should be declared external:
	- [ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-275
enableModule(address) should be declared external:
	- [ModuleManager.enableModule(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40


 - [ ] ID-276
approve(address,uint256) should be declared external:
	- [ERC20.approve(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140


 - [ ] ID-277
createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback) should be declared external:
	- [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91


 - [ ] ID-278
getThreshold() should be declared external:
	- [OwnerManager.getThreshold()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128


 - [ ] ID-279
symbol() should be declared external:
	- [ERC20.symbol()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72)
	- [Loot.symbol()](./contracts/LootERC20.sol#L59-L61)
	- [Shares.symbol()](./contracts/SharesERC20.sol#L85-L87)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72


 - [ ] ID-280
createProxy(address,bytes) should be declared external:
	- [GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-281
isValidSignature(bytes,bytes) should be declared external:
	- [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38)
	- [ISignatureValidator.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38


 - [ ] ID-282
deployModule(address,bytes,uint256) should be declared external:
	- [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-283
name() should be declared external:
	- [ERC20.name()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64)
	- [Loot.name()](./contracts/LootERC20.sol#L54-L56)
	- [Shares.name()](./contracts/SharesERC20.sol#L80-L82)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64


 - [ ] ID-284
encodeMultisend(bytes[],address) should be declared external:
	- [Baal.encodeMultisend(bytes[],address)](./contracts/Baal.sol#L268-L288)

./contracts/Baal.sol#L268-L288


 - [ ] ID-285
setAvatar(address) should be declared external:
	- [Module.setAvatar(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27


./ analyzed (66 contracts with 78 detectors), 286 result(s) found