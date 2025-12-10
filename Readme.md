# Pinocchio Vault
[![Rust](https://img.shields.io/badge/Rust-%23000000.svg?e&logo=rust&logoColor=white)](#)
[![Solana](https://img.shields.io/badge/Solana-9945FF?logo=solana&logoColor=fff)](#)

This is a Pinocchio program, a simple vault that lets users deposit and withdraw lamports. I learned this from Blueshift, and I'm documenting what I learned along the way.

## About

A vault program that allows users to:

- Deposit lamports into their personal vault
- Withdraw all their lamports back from the vault

The key thing I learned is that each user gets their own vault account, which is created using something called a Program Derived Address (PDA). This was a new concept for me!

## What I Learned About PDAs

At first, I thought all accounts needed a private key, but PDAs are different. They're addresses that are deterministically generated from seeds like a formula that always produces the same result.

In my program, the vault PDA is created using:

- The string `"vault"`
- The user's public key
- The program ID

So each user gets a unique vault address that's tied to their wallet. The cool part is that the program can "sign" on behalf of this PDA using the seeds, which is how withdrawals work. I used `find_program_address()` to derive the PDA, and it returns both the address and a "bump" seed that makes the PDA valid.

## Understanding the Account Structure

I learned that in Pinocchio, you manually parse accounts from a slice of `AccountInfo`. This was different from frameworks like Anchor where accounts are automatically deserialized.

For the deposit instruction, I created a `DepositAccounts` struct with:
- `owner` - The user making the transaction (must be a signer)
- `vault` - The PDA vault account (must be owned by System Program)
- `system_program` - Pinocchio's built-in program for transfers

The validation was tricky at first. I learned that I need to:
- Check if the owner is a signer using `is_signer()`
- Verify the vault is owned by the System Program
- Make sure the vault matches the PDA I derive using `find_program_address()`
- Check that the vault is empty (zero lamports) to prevent double deposits

## Deposit Function

Here's what I learned while implementing deposit:

**Check if vault is empty** - I check that `vault.lamports().ne(&0)` to make sure the vault has zero lamports. This prevents someone from depositing into an already used vault.

**Parse instruction data** - The deposit amount comes as bytes in the instruction data. I learned to use `u64::from_le_bytes()` to convert the bytes to a number, and I validate that the amount is not zero.

**Transfer the lamports** - This was my first time using a CPI (Cross-Program Invocation). I learned that `Transfer` is a struct from `pinocchio-system` that calls the System Program to move lamports. I use `.invoke()` to execute the transfer, and the `?` at the end handles errors.

## Withdraw Function

I had to learn about PDA signing, which was the most interesting part:

**Check vault has funds** - I verify that `vault.lamports().ne(&0)` to make sure there's something to withdraw.

**Create signer seeds** - I learned that to sign on behalf of a PDA, I need to provide the seeds that created it, plus the bump.

**Transfer with PDA signing** - We use `invoke_signed()` instead of `invoke()` because the vault needs to sign the transfer. The seeds prove that we are allowed to move funds from this specific PDA. The PDA doesn't have a private key, but the program can sign for it using the seeds!

**Transfer all lamports** - I transfer `vault.lamports()` which is the entire balance. The security guarantee is that only the original depositor can withdraw because only they can provide the correct owner key for PDA derivation.

## Instruction Routing

I learned about instruction discriminators, simple bytes that tell the program which instruction to execute. In my program:
- `0` = Deposit
- `1` = Withdraw

The entry point uses `instruction_data.split_first()` to get the discriminator and route to the right instruction handler. This was simpler than I expected!

## Error Handling

I learned about Pinocchio's error system. The program uses `ProgramError` enum for different error types:
- `NotEnoughAccountKeys` - When accounts array is too short
- `InvalidAccountOwner` - When account ownership is wrong
- `InvalidAccountData` - When account state is invalid (like non empty vault on deposit)
- `InvalidInstructionData` - When instruction data is malformed

I had to be thorough with error checking at every step, this is a trustless environment where malicious inputs are expected!

## No Standard Library

One thing that surprised me was `#![no_std]`. This means the program runs without Rust's standard library, which requires careful memory management. I had to use `core::mem::size_of` instead of `std::mem::size_of`, and be mindful of allocations.

## Running the Program

To build:

```bash
cargo build-sbf
```
