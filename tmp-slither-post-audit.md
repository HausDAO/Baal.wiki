 slither ./ --checklist --markdown-root ./ --exclude-dependencies

'npx hardhat compile --force' running
Generating typings for: 73 artifacts in dir: src/types for target: ethers-v5
Successfully generated 200 typings!
Compiled 69 Solidity files successfully

Solidity 0.8.13 is not fully supported yet. You can still use Hardhat, but some features, like stack traces, might not work correctly.


Summary
 - [arbitrary-send](#arbitrary-send) (1 results) (High)
 - [controlled-delegatecall](#controlled-delegatecall) (2 results) (High)
 - [name-reused](#name-reused) (3 results) (High)
 - [shadowing-state](#shadowing-state) (1 results) (High)
 - [divide-before-multiply](#divide-before-multiply) (8 results) (Medium)
 - [incorrect-equality](#incorrect-equality) (4 results) (Medium)
 - [locked-ether](#locked-ether) (2 results) (Medium)
 - [reentrancy-no-eth](#reentrancy-no-eth) (1 results) (Medium)
 - [uninitialized-local](#uninitialized-local) (1 results) (Medium)
 - [unused-return](#unused-return) (1 results) (Medium)
 - [shadowing-local](#shadowing-local) (1 results) (Low)
 - [missing-zero-check](#missing-zero-check) (11 results) (Low)
 - [calls-loop](#calls-loop) (5 results) (Low)
 - [variable-scope](#variable-scope) (1 results) (Low)
 - [reentrancy-benign](#reentrancy-benign) (4 results) (Low)
 - [reentrancy-events](#reentrancy-events) (9 results) (Low)
 - [timestamp](#timestamp) (9 results) (Low)
 - [assembly](#assembly) (27 results) (Informational)
 - [pragma](#pragma) (1 results) (Informational)
 - [solc-version](#solc-version) (70 results) (Informational)
 - [low-level-calls](#low-level-calls) (13 results) (Informational)
 - [missing-inheritance](#missing-inheritance) (1 results) (Informational)
 - [naming-convention](#naming-convention) (65 results) (Informational)
 - [redundant-statements](#redundant-statements) (2 results) (Informational)
 - [reentrancy-unlimited-gas](#reentrancy-unlimited-gas) (2 results) (Informational)
 - [too-many-digits](#too-many-digits) (7 results) (Informational)
 - [unimplemented-functions](#unimplemented-functions) (2 results) (Informational)
 - [unused-state](#unused-state) (14 results) (Informational)
 - [constable-states](#constable-states) (8 results) (Optimization)
 - [external-function](#external-function) (43 results) (Optimization)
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
[BaalVotes._nonces](./contracts/utils/BaalVotes.sol#L31) shadows:
	- [ERC20Permit._nonces](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L25)

./contracts/utils/BaalVotes.sol#L31


## divide-before-multiply
Impact: Medium
Confidence: Medium
 - [ ] ID-7
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse = (3 * denominator) ^ 2](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L117)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-8
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L122)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-9
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L124)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-10
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L126)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-11
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L123)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-12
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L121)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-13
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[denominator = denominator / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L102)
	-[inverse *= 2 - denominator * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L125)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-14
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) performs a multiplication on the result of a division:
	-[prod0 = prod0 / twos](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L105)
	-[result = prod0 * inverse](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L132)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


## incorrect-equality
Impact: Medium
Confidence: High
 - [ ] ID-15
[BaalVotes._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/utils/BaalVotes.sol#L163-L188) uses a dangerous strict equality:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/utils/BaalVotes.sol#L173-L175)

./contracts/utils/BaalVotes.sol#L163-L188


 - [ ] ID-16
[Baal.state(uint32)](./contracts/Baal.sol#L858-L892) uses a dangerous strict equality:
	- [prop.id == 0](./contracts/Baal.sol#L860)

./contracts/Baal.sol#L858-L892


 - [ ] ID-17
[Baal._safeTransfer(address,address,uint256)](./contracts/Baal.sol#L977-L992) uses a dangerous strict equality:
	- [require(bool,string)(success && (data.length == 0 || abi.decode(data,(bool))),transfer failed)](./contracts/Baal.sol#L988-L991)

./contracts/Baal.sol#L977-L992


 - [ ] ID-18
[Baal.state(uint32)](./contracts/Baal.sol#L858-L892) uses a dangerous strict equality:
	- [prop.votingStarts == 0](./contracts/Baal.sol#L868)

./contracts/Baal.sol#L858-L892


## locked-ether
Impact: Medium
Confidence: High
 - [ ] ID-19
Contract locking ether found:
	Contract [MultiSend](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66) has payable functions:
	 - [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66


 - [ ] ID-20
Contract locking ether found:
	Contract [GnosisSafeProxy](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44) has payable functions:
	 - [GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43)
	But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L13-L44


## reentrancy-no-eth
Impact: Medium
Confidence: Medium
 - [ ] ID-21
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L489-L547):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L540)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [prop.status[3] = true](./contracts/Baal.sol#L542)

./contracts/Baal.sol#L489-L547


## uninitialized-local
Impact: Medium
Confidence: Medium
 - [ ] ID-22
[Baal._ragequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L643) is a local variable never initialized

./contracts/Baal.sol#L643


## unused-return
Impact: Medium
Confidence: Medium
 - [ ] ID-23
[TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123) ignores return value by [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)

./contracts/tools/TributeMinion.sol#L96-L123


## shadowing-local
Impact: Low
Confidence: High
 - [ ] ID-24
[ERC20Permit.constructor(string).name](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L44) shadows:
	- [ERC20.name()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64) (function)
	- [IERC20Metadata.name()](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L17) (function)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L44


## missing-zero-check
Impact: Low
Confidence: Medium
 - [ ] ID-25
[TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8).to](./contracts/mock/TestAvatar.sol#L33) lacks a zero-check on :
		- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L39)
		- [(success,None) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L40)

./contracts/mock/TestAvatar.sol#L33


 - [ ] ID-26
[TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8).to](./contracts/mock/TestAvatar.sol#L44) lacks a zero-check on :
		- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L50)
		- [(success,returnData) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L51)

./contracts/mock/TestAvatar.sol#L44


 - [ ] ID-27
[TestAvatar.enableModule(address)._module](./contracts/mock/TestAvatar.sol#L16) lacks a zero-check on :
		- [module = _module](./contracts/mock/TestAvatar.sol#L17)

./contracts/mock/TestAvatar.sol#L16


 - [ ] ID-28
[Baal.setUp(bytes)._multisendLibrary](./contracts/Baal.sol#L251) lacks a zero-check on :
		- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L277)

./contracts/Baal.sol#L251


 - [ ] ID-29
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisMultisendLibrary](./contracts/BaalSummoner.sol#L44) lacks a zero-check on :
		- [gnosisMultisendLibrary = _gnosisMultisendLibrary](./contracts/BaalSummoner.sol#L56)

./contracts/BaalSummoner.sol#L44


 - [ ] ID-30
[Baal.setUp(bytes)._avatar](./contracts/Baal.sol#L252) lacks a zero-check on :
		- [avatar = _avatar](./contracts/Baal.sol#L263)
		- [target = _avatar](./contracts/Baal.sol#L264)

./contracts/Baal.sol#L252


 - [ ] ID-31
[Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) lacks a zero-check on :
		- [avatar = _avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L25)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-32
[Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) lacks a zero-check on :
		- [target = _target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L33)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-33
[Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L588) lacks a zero-check on :
		- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L592)

./contracts/Baal.sol#L588


 - [ ] ID-34
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._template](./contracts/BaalSummoner.sol#L41) lacks a zero-check on :
		- [template = _template](./contracts/BaalSummoner.sol#L53)

./contracts/BaalSummoner.sol#L41


 - [ ] ID-35
[BaalSummoner.constructor(address,address,address,address,address,address,address,address)._gnosisFallbackLibrary](./contracts/BaalSummoner.sol#L43) lacks a zero-check on :
		- [gnosisFallbackLibrary = _gnosisFallbackLibrary](./contracts/BaalSummoner.sol#L55)

./contracts/BaalSummoner.sol#L43


## calls-loop
Impact: Low
Confidence: Medium
 - [ ] ID-36
[Baal._burnLoot(address,uint256)](./contracts/Baal.sol#L814-L816) has external calls inside a loop: [lootToken.burn(from,loot)](./contracts/Baal.sol#L815)

./contracts/Baal.sol#L814-L816


 - [ ] ID-37
[Baal._mintLoot(address,uint256)](./contracts/Baal.sol#L794-L796) has external calls inside a loop: [lootToken.mint(to,loot)](./contracts/Baal.sol#L795)

./contracts/Baal.sol#L794-L796


 - [ ] ID-38
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) has external calls inside a loop: [require(bool,string)(ISignatureValidator(currentOwner).isValidSignature(data,contractSignature) == EIP1271_MAGIC_VALUE,GS024)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L285)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


 - [ ] ID-39
[Baal._mintShares(address,uint256)](./contracts/Baal.sol#L754-L756) has external calls inside a loop: [sharesToken.mint(to,shares)](./contracts/Baal.sol#L755)

./contracts/Baal.sol#L754-L756


 - [ ] ID-40
[Baal._burnShares(address,uint256)](./contracts/Baal.sol#L774-L776) has external calls inside a loop: [sharesToken.burn(from,shares)](./contracts/Baal.sol#L775)

./contracts/Baal.sol#L774-L776


## variable-scope
Impact: Low
Confidence: High
 - [ ] ID-41
Variable '[ECDSA.tryRecover(bytes32,bytes).r](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62)' in [ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88) potentially used before declaration: [r = mload(uint256)(signature + 0x20)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L81)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62


## reentrancy-benign
Impact: Low
Confidence: Medium
 - [ ] ID-42
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L241-L310):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L268-L271)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L275)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L284-L292)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	State variables written after the call(s):
	- [status = 1](./contracts/Baal.sol#L309)

./contracts/Baal.sol#L241-L310


 - [ ] ID-43
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L319-L381):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L336)
	State variables written after the call(s):
	- [latestSponsoredProposalId = proposalCount](./contracts/Baal.sol#L365)
	- [proposalCount ++](./contracts/Baal.sol#L343)
	- [proposals[proposalCount] = Proposal(proposalCount,latestSponsoredProposalId,uint32(block.timestamp),uint32(block.timestamp) + votingPeriod,uint32(block.timestamp) + votingPeriod + gracePeriod,expiration,baalGas,0,0,0,(false,false,false,false),msg.sender,proposalDataHash,details)](./contracts/Baal.sol#L344-L361)
	- [proposals[proposalCount] = Proposal(proposalCount,0,0,0,0,expiration,baalGas,0,0,0,(false,false,false,false),address(0),proposalDataHash,details)](./contracts/Baal.sol#L344-L361)

./contracts/Baal.sol#L319-L381


 - [ ] ID-44
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L241-L310):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L268-L271)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L275)
	State variables written after the call(s):
	- [multisendLibrary = _multisendLibrary](./contracts/Baal.sol#L277)

./contracts/Baal.sol#L241-L310


 - [ ] ID-45
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L241-L310):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L268-L271)
	State variables written after the call(s):
	- [sharesToken = IBaalToken(Clones.clone(_sharesSingleton))](./contracts/Baal.sol#L274)

./contracts/Baal.sol#L241-L310


## reentrancy-events
Impact: Low
Confidence: Medium
 - [ ] ID-46
Reentrancy in [BaalSummoner.summonBaal(bytes,bytes[],uint256)](./contracts/BaalSummoner.sol#L87-L128):
	External calls:
	- [_baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce))](./contracts/BaalSummoner.sol#L99-L101)
	- [_baal.setUp(_initializer)](./contracts/BaalSummoner.sol#L117)
	Event emitted after the call(s):
	- [SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safeAddr,true)](./contracts/BaalSummoner.sol#L119-L125)

./contracts/BaalSummoner.sol#L87-L128


 - [ ] ID-47
Reentrancy in [TributeMinion.submitTributeProposal(Baal,address,uint256,uint256,uint256,uint32,string)](./contracts/tools/TributeMinion.sol#L96-L123):
	External calls:
	- [baal.submitProposal(encodedProposal,expiration,0,details)](./contracts/tools/TributeMinion.sol#L121)
	Event emitted after the call(s):
	- [TributeProposal(address(baal),token,amount,msg.sender,proposalId)](./contracts/tools/TributeMinion.sol#L122)

./contracts/tools/TributeMinion.sol#L96-L123


 - [ ] ID-48
Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L241-L310):
	External calls:
	- [lootToken.setUp(string(abi.encodePacked(_name, LOOT)),string(abi.encodePacked(_symbol,-LOOT)))](./contracts/Baal.sol#L268-L271)
	- [sharesToken.setUp(_name,_symbol)](./contracts/Baal.sol#L275)
	- [require(bool,string)(exec(multisendLibrary,0,_initializationMultisendData,Enum.Operation.DelegateCall),call failure)](./contracts/Baal.sol#L284-L292)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,_name,_symbol,totalShares(),totalLoot())](./contracts/Baal.sol#L294-L307)

./contracts/Baal.sol#L241-L310


 - [ ] ID-49
Reentrancy in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49):
	External calls:
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L45)
	Event emitted after the call(s):
	- [ModuleProxyCreation(proxy,masterCopy)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L48)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-50
Reentrancy in [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)](./contracts/BaalSummoner.sol#L180-L223):
	External calls:
	- [_baal = Baal(moduleProxyFactory.deployModule(template,_anyCall,_saltNonce))](./contracts/BaalSummoner.sol#L191-L193)
	- [_safe = deployAndSetupSafe(address(_baal),_saltNonce)](./contracts/BaalSummoner.sol#L195)
		- [_safe = GnosisSafe(address(gnosisSafeProxyFactory.createProxy(gnosisSingleton,abi.encodePacked(_saltNonce))))](./contracts/BaalSummoner.sol#L135-L142)
		- [_safe.setup(_owners,1,gnosisMultisendLibrary,_multisendAction,gnosisFallbackLibrary,address(0),0,address(address(0)))](./contracts/BaalSummoner.sol#L166-L175)
	- [_baal.setUp(_initializer)](./contracts/BaalSummoner.sol#L212)
	Event emitted after the call(s):
	- [SummonBaal(address(_baal),address(_baal.lootToken()),address(_baal.sharesToken()),_safe,false)](./contracts/BaalSummoner.sol#L214-L220)

./contracts/BaalSummoner.sol#L180-L223


 - [ ] ID-51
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


 - [ ] ID-52
Reentrancy in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L319-L381):
	External calls:
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L336)
	Event emitted after the call(s):
	- [SubmitProposal(proposalCount,proposalDataHash,votingPeriod,proposalData,expiration,baalGas,selfSponsor,block.timestamp,details)](./contracts/Baal.sol#L368-L378)

./contracts/Baal.sol#L319-L381


 - [ ] ID-53
Reentrancy in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L625-L663):
	External calls:
	- [_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L635)
		- [lootToken.burn(from,loot)](./contracts/Baal.sol#L815)
	- [_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L640)
		- [sharesToken.burn(from,shares)](./contracts/Baal.sol#L775)
	Event emitted after the call(s):
	- [Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens)](./contracts/Baal.sol#L662)

./contracts/Baal.sol#L625-L663


 - [ ] ID-54
Reentrancy in [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L489-L547):
	External calls:
	- [success = processActionProposal(proposalData)](./contracts/Baal.sol#L540)
		- [IGuard(guard).checkTransaction(to,value,data,operation,0,0,0,address(0),address(0),bytes(0x),msg.sender)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L51-L65)
		- [success = IAvatar(target).execTransactionFromModule(to,value,data,operation)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L67-L72)
		- [IGuard(guard).checkAfterExecution(bytes32(0x),success)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L74)
	Event emitted after the call(s):
	- [ProcessProposal(id,prop.status[2],prop.status[3])](./contracts/Baal.sol#L546)

./contracts/Baal.sol#L489-L547


## timestamp
Impact: Low
Confidence: Medium
 - [ ] ID-55
[ERC20Permit.permit(address,address,uint256,uint256,uint8,bytes32,bytes32)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L49-L68) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(block.timestamp <= deadline,ERC20Permit: expired deadline)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L58)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L49-L68


 - [ ] ID-56
[BaalVotes.delegateBySig(address,uint256,uint256,bytes)](./contracts/utils/BaalVotes.sol#L76-L107) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(deadline == 0 || deadline < block.timestamp,expired)](./contracts/utils/BaalVotes.sol#L104)

./contracts/utils/BaalVotes.sol#L76-L107


 - [ ] ID-57
[Baal.state(uint32)](./contracts/Baal.sol#L858-L892) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.id == 0](./contracts/Baal.sol#L860)
	- [prop.votingStarts == 0](./contracts/Baal.sol#L868)
	- [block.timestamp <= prop.votingEnds](./contracts/Baal.sol#L872)
	- [block.timestamp <= prop.graceEnds](./contracts/Baal.sol#L876)
	- [prop.noVotes >= prop.yesVotes](./contracts/Baal.sol#L880)

./contracts/Baal.sol#L858-L892


 - [ ] ID-58
[Baal.cancelProposal(uint32)](./contracts/Baal.sol#L567-L579) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(msg.sender == prop.sponsor || sharesToken.getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable)](./contracts/Baal.sol#L570-L576)

./contracts/Baal.sol#L567-L579


 - [ ] ID-59
[BaalVotes.getPriorVotes(address,uint256)](./contracts/utils/BaalVotes.sol#L194-L223) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(timeStamp < block.timestamp,!determined)](./contracts/utils/BaalVotes.sol#L200)

./contracts/utils/BaalVotes.sol#L194-L223


 - [ ] ID-60
[BaalVotes._writeCheckpoint(address,uint256,uint256,uint256)](./contracts/utils/BaalVotes.sol#L163-L188) uses timestamp for comparisons
	Dangerous comparisons:
	- [nCheckpoints != 0 && getCheckpoint(delegatee,nCheckpoints - 1).fromTimeStamp == timeStamp](./contracts/utils/BaalVotes.sol#L173-L175)

./contracts/utils/BaalVotes.sol#L163-L188


 - [ ] ID-61
[Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L489-L547) uses timestamp for comparisons
	Dangerous comparisons:
	- [prop.expiration != 0 && prop.expiration < block.timestamp](./contracts/Baal.sol#L521)

./contracts/Baal.sol#L489-L547


 - [ ] ID-62
[Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L319-L381) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L325-L329)

./contracts/Baal.sol#L319-L381


 - [ ] ID-63
[Baal.sponsorProposal(uint32)](./contracts/Baal.sol#L385-L411) uses timestamp for comparisons
	Dangerous comparisons:
	- [require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L390-L394)

./contracts/Baal.sol#L385-L411


## assembly
Impact: Informational
Confidence: High
 - [ ] ID-64
[StorageAccessible.simulateAndRevert(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L38-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L36-L46


 - [ ] ID-65
[GuardManager.setGuard(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L37-L39)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L34-L41


 - [ ] ID-66
[MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L29-L64)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-67
[ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L68-L72)
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L80-L83)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L88


 - [ ] ID-68
[CompatibilityFallbackHandler.simulate(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L95-L142)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L87-L143


 - [ ] ID-69
[Address.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/Address.sol#L213-L216)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221


 - [ ] ID-70
[Clones.predictDeterministicAddress(address,bytes32,address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L65-L74)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75


 - [ ] ID-71
[GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L19-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-72
[Executor.execute(address,uint256,bytes,Enum.Operation,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L17-L19)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L22-L24)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26


 - [ ] ID-73
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L28-L42)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


 - [ ] ID-74
[SecuredTokenTransfer.transferToken(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L19-L33)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L11-L34


 - [ ] ID-75
[Math.mulDiv(uint256,uint256,uint256)](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L66-L70)
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L86-L93)
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L100-L109)

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L55-L135


 - [ ] ID-76
[FallbackManager.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L35-L51)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L32-L52


 - [ ] ID-77
[GnosisSafe.checkNSignatures(bytes32,bytes,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L273-L275)
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L281-L284)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L240-L304


 - [ ] ID-78
[Clones.cloneDeterministic(address,bytes32)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L46-L52)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54


 - [ ] ID-79
[GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L69-L73)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L61-L75


 - [ ] ID-80
[ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L88-L100)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-81
[ModuleManager.getModulesPaginated(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L129-L131)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L114-L132


 - [ ] ID-82
[GnosisSafe.getChainId()](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L343-L345)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L340-L347


 - [ ] ID-83
[ModuleProxyFactory.createProxy(address,bytes32)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L19-L34) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L30-L32)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L19-L34


 - [ ] ID-84
[Clones.clone(address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L27-L33)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35


 - [ ] ID-85
[StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L17-L20)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-86
[AddressUpgradeable.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194) uses assembly
	- [INLINE ASM](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L186-L189)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L174-L194


 - [ ] ID-87
[GuardManager.getGuard()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L46-L48)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L43-L49


 - [ ] ID-88
[GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L51-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L42-L55


 - [ ] ID-89
[SignatureDecoder.signatureSplit(bytes,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L24-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L11-L35


 - [ ] ID-90
[FallbackManager.internalSetFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20) uses assembly
	- [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L17-L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L14-L20


## pragma
Impact: Informational
Confidence: High
 - [ ] ID-91
Different versions of Solidity are used:
	- Version used: ['0.8.13', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1', '^0.8.2']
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
	- [^0.8.0](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L4)
	- [^0.8.2](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-IERC20Permit.sol#L4)
	- [^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Arrays.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Counters.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4)
	- [^0.8.0](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L4)
	- [0.8.13](./contracts/Baal.sol#L10)
	- [0.8.13](./contracts/BaalSummoner.sol#L2)
	- [0.8.13](./contracts/LootERC20.sol#L2)
	- [0.8.13](./contracts/SharesERC20.sol#L1)
	- [0.8.13](./contracts/fixtures/GnosisImports.sol#L2)
	- [0.8.13](./contracts/interfaces/IBaal.sol#L2)
	- [0.8.13](./contracts/interfaces/IBaalToken.sol#L2)
	- [0.8.13](./contracts/mock/MockBaal.sol#L2)
	- [0.8.13](./contracts/tools/TributeMinion.sol#L2)
	- [0.8.13](./contracts/utils/BaalVotes.sol#L2)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


## solc-version
Impact: Informational
Confidence: High
 - [ ] ID-92
solc-0.8.13 is not recommended for deployment

 - [ ] ID-93
Pragma version[0.8.13](./contracts/utils/Poster.sol#L14) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/utils/Poster.sol#L14


 - [ ] ID-94
Pragma version[0.8.13](./contracts/mock/TestERC20.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/mock/TestERC20.sol#L2


 - [ ] ID-95
Pragma version[0.8.13](./contracts/mock/TestAvatar.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/mock/TestAvatar.sol#L2


 - [ ] ID-96
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SelfAuthorized.sol#L2


 - [ ] ID-97
Pragma version[0.8.13](./contracts/mock/MockBaal.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/mock/MockBaal.sol#L2


 - [ ] ID-98
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4


 - [ ] ID-99
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4


 - [ ] ID-100
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L4


 - [ ] ID-101
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-IERC20Permit.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-IERC20Permit.sol#L4


 - [ ] ID-102
Pragma version[0.8.13](./contracts/SharesERC20.sol#L1) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/SharesERC20.sol#L1


 - [ ] ID-103
Pragma version[0.8.13](./contracts/fixtures/GnosisImports.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/fixtures/GnosisImports.sol#L2


 - [ ] ID-104
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L4


 - [ ] ID-105
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Arrays.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Arrays.sol#L4


 - [ ] ID-106
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L4


 - [ ] ID-107
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC721TokenReceiver.sol#L2


 - [ ] ID-108
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/math/Math.sol#L4


 - [ ] ID-109
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L2


 - [ ] ID-110
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/external/GnosisSafeMath.sol#L2


 - [ ] ID-111
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2


 - [ ] ID-112
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2


 - [ ] ID-113
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Context.sol#L4


 - [ ] ID-114
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC1155TokenReceiver.sol#L2


 - [ ] ID-115
Pragma version[^0.8.2](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4


 - [ ] ID-116
Pragma version[0.8.13](./contracts/LootERC20.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/LootERC20.sol#L2


 - [ ] ID-117
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4


 - [ ] ID-118
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L2


 - [ ] ID-119
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L2


 - [ ] ID-120
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L2


 - [ ] ID-121
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L2


 - [ ] ID-122
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L2


 - [ ] ID-123
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L4


 - [ ] ID-124
Pragma version[0.8.13](./contracts/BaalSummoner.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/BaalSummoner.sol#L2


 - [ ] ID-125
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Address.sol#L4


 - [ ] ID-126
Pragma version[0.8.13](./contracts/tools/TributeMinion.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/tools/TributeMinion.sol#L2


 - [ ] ID-127
Pragma version[>=0.8.0](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2) allows old versions

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L2


 - [ ] ID-128
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L4


 - [ ] ID-129
Pragma version[0.8.13](./contracts/utils/BaalVotes.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/utils/BaalVotes.sol#L2


 - [ ] ID-130
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ERC777TokensRecipient.sol#L2


 - [ ] ID-131
Pragma version[0.8.13](./contracts/interfaces/IBaal.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/interfaces/IBaal.sol#L2


 - [ ] ID-132
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L2


 - [ ] ID-133
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/IProxyCreationCallback.sol#L2


 - [ ] ID-134
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IGuard.sol#L2


 - [ ] ID-135
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Counters.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Counters.sol#L4


 - [ ] ID-136
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SecuredTokenTransfer.sol#L2


 - [ ] ID-137
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4


 - [ ] ID-138
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L2


 - [ ] ID-139
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L4


 - [ ] ID-140
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L2


 - [ ] ID-141
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L2


 - [ ] ID-142
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4


 - [ ] ID-143
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L2


 - [ ] ID-144
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2


 - [ ] ID-145
Pragma version[0.8.13](./contracts/interfaces/IBaalToken.sol#L2) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/interfaces/IBaalToken.sol#L2


 - [ ] ID-146
Pragma version[0.8.13](./contracts/Baal.sol#L10) necessitates a version too recent to be trusted. Consider deploying with 0.6.12/0.7.6/0.8.7

./contracts/Baal.sol#L10


 - [ ] ID-147
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/SignatureDecoder.sol#L2


 - [ ] ID-148
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/interfaces/IAvatar.sol#L4


 - [ ] ID-149
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4


 - [ ] ID-150
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L2


 - [ ] ID-151
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/IERC165.sol#L2


 - [ ] ID-152
Pragma version[^0.8.2](./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol#L4


 - [ ] ID-153
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2) is too complex

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L2


 - [ ] ID-154
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/introspection/IERC165.sol#L4


 - [ ] ID-155
Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L4


 - [ ] ID-156
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/EtherPaymentFallback.sol#L2


 - [ ] ID-157
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L2


 - [ ] ID-158
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L4


 - [ ] ID-159
Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L4


 - [ ] ID-160
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L2


 - [ ] ID-161
Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L2


## low-level-calls
Impact: Informational
Confidence: High
 - [ ] ID-162
Low level call in [TestAvatar.execTransactionFromModule(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L32-L41):
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L39)
	- [(success,None) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L40)

./contracts/mock/TestAvatar.sol#L32-L41


 - [ ] ID-163
Low level call in [TestAvatar.execTransactionFromModuleReturnData(address,uint256,bytes,uint8)](./contracts/mock/TestAvatar.sol#L43-L52):
	- [(success,None) = to.delegatecall(data)](./contracts/mock/TestAvatar.sol#L50)
	- [(success,returnData) = to.call{value: value}(data)](./contracts/mock/TestAvatar.sol#L51)

./contracts/mock/TestAvatar.sol#L43-L52


 - [ ] ID-164
Low level call in [AddressUpgradeable.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L137)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L128-L139


 - [ ] ID-165
Low level call in [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49):
	- [(success) = proxy.call(initializer)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L45)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-166
Low level call in [AddressUpgradeable.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L63)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L60-L65


 - [ ] ID-167
Low level call in [AddressUpgradeable.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L164)

./node_modules/@openzeppelin/contracts-upgradeable/utils/AddressUpgradeable.sol#L157-L166


 - [ ] ID-168
Low level call in [Baal.executeAsBaal(address,uint256,bytes)](./contracts/Baal.sol#L587-L594):
	- [(success) = _to.call{value: _value}(_data)](./contracts/Baal.sol#L592)

./contracts/Baal.sol#L587-L594


 - [ ] ID-169
Low level call in [Baal._ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L625-L663):
	- [(balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(target)))](./contracts/Baal.sol#L644-L646)

./contracts/Baal.sol#L625-L663


 - [ ] ID-170
Low level call in [Baal.submitProposal(bytes,uint32,uint256,string)](./contracts/Baal.sol#L319-L381):
	- [(_success) = target.call{value: msg.value}()](./contracts/Baal.sol#L336)

./contracts/Baal.sol#L319-L381


 - [ ] ID-171
Low level call in [Address.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65):
	- [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts/utils/Address.sol#L63)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65


 - [ ] ID-172
Low level call in [Address.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139):
	- [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L137)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139


 - [ ] ID-173
Low level call in [Address.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166):
	- [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L164)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166


 - [ ] ID-174
Low level call in [Address.functionDelegateCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193):
	- [(success,returndata) = target.delegatecall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L191)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193


## missing-inheritance
Impact: Informational
Confidence: High
 - [ ] ID-175
[BaseGuard](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38) should inherit from [Guard](./node_modules/@gnosis.pm/safe-contracts/contracts/base/GuardManager.sol#L7-L23)

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38


## naming-convention
Impact: Informational
Confidence: High
 - [ ] ID-176
Parameter [TestAvatar.isModuleEnabled(address)._module](./contracts/mock/TestAvatar.sol#L24) is not in mixedCase

./contracts/mock/TestAvatar.sol#L24


 - [ ] ID-177
Parameter [TestAvatar.enableModule(address)._module](./contracts/mock/TestAvatar.sol#L16) is not in mixedCase

./contracts/mock/TestAvatar.sol#L16


 - [ ] ID-178
Parameter [TributeMinion.releaseEscrow(address,uint32)._proposalId](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-179
Parameter [Baal.executeAsBaal(address,uint256,bytes)._data](./contracts/Baal.sol#L590) is not in mixedCase

./contracts/Baal.sol#L590


 - [ ] ID-180
Parameter [Baal.executeAsBaal(address,uint256,bytes)._value](./contracts/Baal.sol#L589) is not in mixedCase

./contracts/Baal.sol#L589


 - [ ] ID-181
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._calls](./contracts/BaalSummoner.sol#L65) is not in mixedCase

./contracts/BaalSummoner.sol#L65


 - [ ] ID-182
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L76


 - [ ] ID-183
Parameter [Baal.hashOperation(bytes)._transactions](./contracts/Baal.sol#L954) is not in mixedCase

./contracts/Baal.sol#L954


 - [ ] ID-184
Parameter [GnosisSafeProxyFactory.calculateCreateProxyWithNonceAddress(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L100


 - [ ] ID-185
Parameter [Baal.encodeMultisend(bytes[],address)._calls](./contracts/Baal.sol#L217) is not in mixedCase

./contracts/Baal.sol#L217


 - [ ] ID-186
Parameter [Guardable.setGuard(address)._guard](./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L19) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/guard/Guardable.sol#L19


 - [ ] ID-187
Parameter [BaalSummoner.deployAndSetupSafe(address,uint256)._moduleAddr](./contracts/BaalSummoner.sol#L130) is not in mixedCase

./contracts/BaalSummoner.sol#L130


 - [ ] ID-188
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-189
Variable [Shares.__symbol](./contracts/SharesERC20.sol#L17) is not in mixedCase

./contracts/SharesERC20.sol#L17


 - [ ] ID-190
Parameter [MockBaal.mintLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-191
Parameter [Baal.encodeMultisend(bytes[],address)._target](./contracts/Baal.sol#L217) is not in mixedCase

./contracts/Baal.sol#L217


 - [ ] ID-192
Variable [ContextUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L36


 - [ ] ID-193
Parameter [OwnerManager.setupOwners(address[],uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-194
Parameter [BaalSummoner.summonBaalAndSafe(bytes,bytes[],uint256)._saltNonce](./contracts/BaalSummoner.sol#L183) is not in mixedCase

./contracts/BaalSummoner.sol#L183


 - [ ] ID-195
Parameter [GnosisSafe.setup(address[],uint256,address,bytes,address,address,uint256,address)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L77


 - [ ] ID-196
Parameter [Module.setTarget(address)._target](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31


 - [ ] ID-197
Parameter [OwnerManager.changeThreshold(uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L117


 - [ ] ID-198
Function [OwnableUpgradeable.__Ownable_init()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L29-L31


 - [ ] ID-199
Parameter [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L83


 - [ ] ID-200
Parameter [MockBaal.mintLoot(address,uint256)._to](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26


 - [ ] ID-201
Parameter [OwnerManager.addOwnerWithThreshold(address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51


 - [ ] ID-202
Variable [OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94


 - [ ] ID-203
Parameter [OwnerManager.removeOwner(address,address,uint256)._threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L73


 - [ ] ID-204
Variable [EIP712._TYPE_HASH](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L37) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L37


 - [ ] ID-205
Variable [Shares.__name](./contracts/SharesERC20.sol#L16) is not in mixedCase

./contracts/SharesERC20.sol#L16


 - [ ] ID-206
Parameter [GnosisSafe.encodeTransactionData(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L375


 - [ ] ID-207
Parameter [Baal.executeAsBaal(address,uint256,bytes)._to](./contracts/Baal.sol#L588) is not in mixedCase

./contracts/Baal.sol#L588


 - [ ] ID-208
Parameter [GnosisSafeProxyFactory.deployProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L43


 - [ ] ID-209
Parameter [BaalSummoner.deployAndSetupSafe(address,uint256)._saltNonce](./contracts/BaalSummoner.sol#L130) is not in mixedCase

./contracts/BaalSummoner.sol#L130


 - [ ] ID-210
Function [ContextUpgradeable.__Context_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L21-L22


 - [ ] ID-211
Variable [EIP712._CACHED_THIS](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L33) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L33


 - [ ] ID-212
Parameter [Baal.setShamans(address[],uint256[])._permissions](./contracts/Baal.sol#L673) is not in mixedCase

./contracts/Baal.sol#L673


 - [ ] ID-213
Variable [ERC20Permit._PERMIT_TYPEHASH_DEPRECATED_SLOT](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37) is not in mixedCase

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37


 - [ ] ID-214
Function [IERC20Permit.DOMAIN_SEPARATOR()](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-IERC20Permit.sol#L59) is not in mixedCase

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-IERC20Permit.sol#L59


 - [ ] ID-215
Parameter [OwnerManager.setupOwners(address[],uint256)._owners](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L22


 - [ ] ID-216
Parameter [TributeMinion.releaseEscrow(address,uint32)._baal](./contracts/tools/TributeMinion.sol#L125) is not in mixedCase

./contracts/tools/TributeMinion.sol#L125


 - [ ] ID-217
Parameter [BaalSummoner.summonBaal(bytes,bytes[],uint256)._saltNonce](./contracts/BaalSummoner.sol#L90) is not in mixedCase

./contracts/BaalSummoner.sol#L90


 - [ ] ID-218
Parameter [Baal.setGovernanceConfig(bytes)._governanceConfig](./contracts/Baal.sol#L820) is not in mixedCase

./contracts/Baal.sol#L820


 - [ ] ID-219
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes32,bytes)._dataHash](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L66


 - [ ] ID-220
Variable [EIP712._CACHED_CHAIN_ID](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L32) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L32


 - [ ] ID-221
Function [ERC20Permit.DOMAIN_SEPARATOR()](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L81-L83) is not in mixedCase

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L81-L83


 - [ ] ID-222
Parameter [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)._nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L418


 - [ ] ID-223
Parameter [Module.setAvatar(address)._avatar](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23) is not in mixedCase

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23


 - [ ] ID-224
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._signature](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-225
Function [OwnableUpgradeable.__Ownable_init_unchained()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L33-L35


 - [ ] ID-226
Parameter [SignMessageLib.signMessage(bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L20


 - [ ] ID-227
Parameter [BaalSummoner.encodeMultisend(bytes[],address)._target](./contracts/BaalSummoner.sol#L65) is not in mixedCase

./contracts/BaalSummoner.sol#L65


 - [ ] ID-228
Parameter [Baal.setShamans(address[],uint256[])._shamans](./contracts/Baal.sol#L672) is not in mixedCase

./contracts/Baal.sol#L672


 - [ ] ID-229
Parameter [Baal.setUp(bytes)._initializationParams](./contracts/Baal.sol#L241) is not in mixedCase

./contracts/Baal.sol#L241


 - [ ] ID-230
Variable [EIP712._HASHED_NAME](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L35) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L35


 - [ ] ID-231
Parameter [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)._data](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28


 - [ ] ID-232
Variable [Loot.__symbol](./contracts/LootERC20.sol#L14) is not in mixedCase

./contracts/LootERC20.sol#L14


 - [ ] ID-233
Parameter [MockBaal.burnLoot(address,uint256)._from](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-234
Variable [BaalVotes._nonces](./contracts/utils/BaalVotes.sol#L31) is not in mixedCase

./contracts/utils/BaalVotes.sol#L31


 - [ ] ID-235
Function [ContextUpgradeable.__Context_init()](./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19) is not in mixedCase

./node_modules/@openzeppelin/contracts-upgradeable/utils/ContextUpgradeable.sol#L18-L19


 - [ ] ID-236
Variable [Loot.__name](./contracts/LootERC20.sol#L13) is not in mixedCase

./contracts/LootERC20.sol#L13


 - [ ] ID-237
Parameter [MockBaal.burnLoot(address,uint256)._amount](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30


 - [ ] ID-238
Variable [EIP712._CACHED_DOMAIN_SEPARATOR](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L31) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L31


 - [ ] ID-239
Parameter [GnosisSafeProxyFactory.createProxyWithNonce(address,bytes,uint256)._singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62) is not in mixedCase

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L62


 - [ ] ID-240
Variable [EIP712._HASHED_VERSION](./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L36) is not in mixedCase

./node_modules/@openzeppelin/contracts/utils/cryptography/draft-EIP712.sol#L36


## redundant-statements
Impact: Informational
Confidence: High
 - [ ] ID-241
Redundant expression "[calldataPayload](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L92


 - [ ] ID-242
Redundant expression "[targetContract](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91)" in[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L91


## reentrancy-unlimited-gas
Impact: Informational
Confidence: Medium
 - [ ] ID-243
Reentrancy in [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194):
	External calls:
	- [payment = handlePayment(gasUsed,baseGas,gasPrice,gasToken,refundReceiver)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L184)
		- [require(bool,string)(receiver.send(payment),GS011)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L208)
	Event emitted after the call(s):
	- [ExecutionFailure(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L187)
	- [ExecutionSuccess(txHash,payment)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L186)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-244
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
 - [ ] ID-245
[Clones.predictDeterministicAddress(address,bytes32,address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_predictDeterministicAddress_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf3ff00000000000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L69)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75


 - [ ] ID-246
[Clones.cloneDeterministic(address,bytes32)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_cloneDeterministic_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L50)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54


 - [ ] ID-247
[GnosisSafeProxy.fallback()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43) uses literals with too many digits:
	- [calldataload(uint256)(0) == 0xa619486e00000000000000000000000000000000000000000000000000000000](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L31-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxy.sol#L26-L43


 - [ ] ID-248
[Clones.clone(address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_clone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L29)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35


 - [ ] ID-249
[Clones.cloneDeterministic(address,bytes32)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_cloneDeterministic_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L48)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L44-L54


 - [ ] ID-250
[Clones.clone(address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_clone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L31)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L25-L35


 - [ ] ID-251
[Clones.predictDeterministicAddress(address,bytes32,address)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75) uses literals with too many digits:
	- [mstore(uint256,uint256)(ptr_predictDeterministicAddress_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L67)

./node_modules/@openzeppelin/contracts/proxy/Clones.sol#L59-L75


## unimplemented-functions
Impact: Informational
Confidence: High
 - [ ] ID-252
[CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144) does not implement functions:
	- [DefaultCallbackHandler.onERC1155BatchReceived(address,address,uint256[],uint256[],bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L25-L33)
	- [DefaultCallbackHandler.onERC1155Received(address,address,uint256,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L15-L23)
	- [DefaultCallbackHandler.onERC721Received(address,address,uint256,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L35-L42)
	- [DefaultCallbackHandler.supportsInterface(bytes4)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L55-L60)
	- [DefaultCallbackHandler.tokensReceived(address,address,address,uint256,bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/DefaultCallbackHandler.sol#L44-L53)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144


 - [ ] ID-253
[BaseGuard](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38) does not implement functions:
	- [BaseGuard.checkAfterExecution(bytes32,bool)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L37)
	- [BaseGuard.checkTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes,address)](./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L23-L35)

./node_modules/@gnosis.pm/zodiac/contracts/guard/BaseGuard.sol#L8-L38


## unused-state
Impact: Informational
Confidence: High
 - [ ] ID-254
[OwnableUpgradeable.__gap](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94) is never used in [Baal](./contracts/Baal.sol#L23-L993)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L94


 - [ ] ID-255
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


 - [ ] ID-256
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-257
[ERC20Permit._PERMIT_TYPEHASH_DEPRECATED_SLOT](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37) is never used in [Loot](./contracts/LootERC20.sol#L11-L86)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37


 - [ ] ID-258
[GnosisSafeStorage.owners](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L12


 - [ ] ID-259
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-260
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-261
[GnosisSafeStorage.approvedHashes](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L20


 - [ ] ID-262
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) is never used in [GnosisSafe](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L19-L422)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-263
[GnosisSafeStorage.modules](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L10


 - [ ] ID-264
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-265
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) is never used in [SignMessageLib](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/SignMessage.sol#L9-L34)

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-266
[CompatibilityFallbackHandler.SIMULATE_SELECTOR](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16) is never used in [CompatibilityFallbackHandler](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L10-L144)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L16


 - [ ] ID-267
[ERC20Permit._PERMIT_TYPEHASH_DEPRECATED_SLOT](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37) is never used in [Shares](./contracts/SharesERC20.sol#L14-L88)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37


## constable-states
Impact: Optimization
Confidence: High
 - [ ] ID-268
[GnosisSafeStorage.ownerCount](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L13


 - [ ] ID-269
[GnosisSafeStorage.threshold](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L14


 - [ ] ID-270
[Singleton.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Singleton.sol#L10


 - [ ] ID-271
[GnosisSafeStorage.singleton](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L8


 - [ ] ID-272
[GnosisSafeStorage.nonce](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L17


 - [ ] ID-273
[GnosisSafe._deprecatedDomainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L52


 - [ ] ID-274
[GnosisSafeStorage.domainSeparator](./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18) should be constant

./node_modules/@gnosis.pm/safe-contracts/contracts/examples/libraries/GnosisSafeStorage.sol#L18


 - [ ] ID-275
[ERC20Permit._PERMIT_TYPEHASH_DEPRECATED_SLOT](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37) should be constant

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L37


## external-function
Impact: Optimization
Confidence: High
 - [ ] ID-276
multiSend(bytes) should be declared external:
	- [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65


 - [ ] ID-277
removeOwner(address,address,uint256) should be declared external:
	- [OwnerManager.removeOwner(address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L70-L86


 - [ ] ID-278
getOwners() should be declared external:
	- [OwnerManager.getOwners()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L136-L148


 - [ ] ID-279
transferFrom(address,address,uint256) should be declared external:
	- [ERC20.transferFrom(address,address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167


 - [ ] ID-280
getStorageAt(uint256,uint256) should be declared external:
	- [StorageAccessible.getStorageAt(uint256,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23)

./node_modules/@gnosis.pm/safe-contracts/contracts/common/StorageAccessible.sol#L13-L23


 - [ ] ID-281
execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes) should be declared external:
	- [GnosisSafe.execTransaction(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L111-L194


 - [ ] ID-282
renounceOwnership() should be declared external:
	- [Ownable.renounceOwnership()](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L61-L63)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L61-L63


 - [ ] ID-283
disableModule(address,address) should be declared external:
	- [ModuleManager.disableModule(address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L47-L54


 - [ ] ID-284
permit(address,address,uint256,uint256,uint8,bytes32,bytes32) should be declared external:
	- [ERC20Permit.permit(address,address,uint256,uint256,uint8,bytes32,bytes32)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L49-L68)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L49-L68


 - [ ] ID-285
swapOwner(address,address,address) should be declared external:
	- [OwnerManager.swapOwner(address,address,address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L94-L111


 - [ ] ID-286
decimals() should be declared external:
	- [ERC20.decimals()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89


 - [ ] ID-287
getCurrentVotes(address) should be declared external:
	- [BaalVotes.getCurrentVotes(address)](./contracts/utils/BaalVotes.sol#L228-L240)

./contracts/utils/BaalVotes.sol#L228-L240


 - [ ] ID-288
delegateBySig(address,uint256,uint256,bytes) should be declared external:
	- [BaalVotes.delegateBySig(address,uint256,uint256,bytes)](./contracts/utils/BaalVotes.sol#L76-L107)

./contracts/utils/BaalVotes.sol#L76-L107


 - [ ] ID-289
setUp(bytes) should be declared external:
	- [Baal.setUp(bytes)](./contracts/Baal.sol#L241-L310)
	- [FactoryFriendly.setUp(bytes)](./node_modules/@gnosis.pm/zodiac/contracts/factory/FactoryFriendly.sol#L9)

./contracts/Baal.sol#L241-L310


 - [ ] ID-290
getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256) should be declared external:
	- [GnosisSafe.getTransactionHash(address,uint256,bytes,Enum.Operation,uint256,uint256,uint256,address,address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421)

./node_modules/@gnosis.pm/safe-contracts/contracts/GnosisSafe.sol#L408-L421


 - [ ] ID-291
delegate(address) should be declared external:
	- [BaalVotes.delegate(address)](./contracts/utils/BaalVotes.sol#L67-L69)

./contracts/utils/BaalVotes.sol#L67-L69


 - [ ] ID-292
getMessageHash(bytes) should be declared external:
	- [CompatibilityFallbackHandler.getMessageHash(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L43-L45


 - [ ] ID-293
decreaseAllowance(address,uint256) should be declared external:
	- [ERC20.decreaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210


 - [ ] ID-294
transfer(address,uint256) should be declared external:
	- [ERC20.transfer(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117


 - [ ] ID-295
increaseAllowance(address,uint256) should be declared external:
	- [ERC20.increaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185


 - [ ] ID-296
isModuleEnabled(address) should be declared external:
	- [ModuleManager.isModuleEnabled(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L105-L107


 - [ ] ID-297
balanceOfAt(address,uint256) should be declared external:
	- [ERC20Snapshot.balanceOfAt(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L106-L110)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L106-L110


 - [ ] ID-298
proxyRuntimeCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyRuntimeCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L28-L30


 - [ ] ID-299
isOwner(address) should be declared external:
	- [OwnerManager.isOwner(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L130-L132


 - [ ] ID-300
setTarget(address) should be declared external:
	- [Module.setTarget(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L31-L35


 - [ ] ID-301
proxyCreationCode() should be declared external:
	- [GnosisSafeProxyFactory.proxyCreationCode()](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L33-L35


 - [ ] ID-302
setFallbackHandler(address) should be declared external:
	- [FallbackManager.setFallbackHandler(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/FallbackManager.sol#L26-L29


 - [ ] ID-303
transferOwnership(address) should be declared external:
	- [Ownable.transferOwnership(address)](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L69-L72)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L69-L72


 - [ ] ID-304
totalSupplyAt(uint256) should be declared external:
	- [ERC20Snapshot.totalSupplyAt(uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L115-L119)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/ERC20Snapshot.sol#L115-L119


 - [ ] ID-305
nonces(address) should be declared external:
	- [ERC20Permit.nonces(address)](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L73-L75)

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol#L73-L75


 - [ ] ID-306
getPriorVotes(address,uint256) should be declared external:
	- [BaalVotes.getPriorVotes(address,uint256)](./contracts/utils/BaalVotes.sol#L194-L223)

./contracts/utils/BaalVotes.sol#L194-L223


 - [ ] ID-307
addOwnerWithThreshold(address,uint256) should be declared external:
	- [OwnerManager.addOwnerWithThreshold(address,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L51-L62


 - [ ] ID-308
renounceOwnership() should be declared external:
	- [OwnableUpgradeable.renounceOwnership()](./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L66-L68)

./node_modules/@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol#L66-L68


 - [ ] ID-309
execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation) should be declared external:
	- [ModuleManager.execTransactionFromModuleReturnData(address,uint256,bytes,Enum.Operation)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L80-L101


 - [ ] ID-310
enableModule(address) should be declared external:
	- [ModuleManager.enableModule(address)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/ModuleManager.sol#L32-L40


 - [ ] ID-311
approve(address,uint256) should be declared external:
	- [ERC20.approve(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140


 - [ ] ID-312
createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback) should be declared external:
	- [GnosisSafeProxyFactory.createProxyWithCallback(address,bytes,uint256,IProxyCreationCallback)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L82-L91


 - [ ] ID-313
getThreshold() should be declared external:
	- [OwnerManager.getThreshold()](./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/OwnerManager.sol#L126-L128


 - [ ] ID-314
symbol() should be declared external:
	- [ERC20.symbol()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72)
	- [Loot.symbol()](./contracts/LootERC20.sol#L45-L47)
	- [Shares.symbol()](./contracts/SharesERC20.sol#L48-L50)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72


 - [ ] ID-315
createProxy(address,bytes) should be declared external:
	- [GnosisSafeProxyFactory.createProxy(address,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25)

./node_modules/@gnosis.pm/safe-contracts/contracts/proxies/GnosisSafeProxyFactory.sol#L15-L25


 - [ ] ID-316
isValidSignature(bytes,bytes) should be declared external:
	- [CompatibilityFallbackHandler.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38)
	- [ISignatureValidator.isValidSignature(bytes,bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/interfaces/ISignatureValidator.sol#L19)

./node_modules/@gnosis.pm/safe-contracts/contracts/handler/CompatibilityFallbackHandler.sol#L28-L38


 - [ ] ID-317
deployModule(address,bytes,uint256) should be declared external:
	- [ModuleProxyFactory.deployModule(address,bytes,uint256)](./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49)

./node_modules/@gnosis.pm/zodiac/contracts/factory/ModuleProxyFactory.sol#L36-L49


 - [ ] ID-318
setAvatar(address) should be declared external:
	- [Module.setAvatar(address)](./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27)

./node_modules/@gnosis.pm/zodiac/contracts/core/Module.sol#L23-L27


./ analyzed (73 contracts with 78 detectors), 319 result(s) found