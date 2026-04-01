# Tiered-royalty-token-different-fee-per-tier-
Tiered royalty token (different fee per tier)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract TierRoyaltyToken is ERC20 {
    mapping(address => uint8) public tier; // 0,1,2

    constructor() ERC20("TierRoyalty", "TRT") {
        _mint(msg.sender, 1000 ether);
    }

    function setTier(address u, uint8 t) public {
        tier[u] = t;
    }

    function _transfer(address from, address to, uint256 amount) internal override {
        uint8 t = tier[from];
        uint256 fee = (t == 0) ? 0 : (t == 1 ? amount / 100 : amount / 50);
        uint256 sendAmount = amount - fee;
        super._transfer(from, address(0), fee);
        super._transfer(from, to, sendAmount);
    }
}
