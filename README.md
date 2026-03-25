# Multi-Sig-Wallet
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleMultiSig {
    address[3] public owners;
    uint256 public required = 2;

    constructor(address[3] memory _owners) {
        owners = _owners;
    }

    function execute(address target, uint256 value, bytes memory data) public {
        uint256 count = 0;
        for (uint i = 0; i < 3; i++) {
            if (msg.sender == owners[i]) count++;
        }
        require(count >= required, "Not enough signatures");
        (bool success,) = target.call{value: value}(data);
        require(success, "Transaction failed");
    }

    receive() external payable {}
}
