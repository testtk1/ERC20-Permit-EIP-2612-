# ERC20-Permit-EIP-2612-
ERC20 Permit (EIP‑2612)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/extensions/draft-ERC20Permit.sol";

contract PermitToken is ERC20Permit {
    constructor() ERC20("PermitToken", "PRM") ERC20Permit("PermitToken") {
        _mint(msg.sender, 1000 ether);
    }
}
