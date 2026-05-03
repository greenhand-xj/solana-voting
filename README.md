# Voting Program

A Solana on-chain voting program built with Anchor.

## Features

- Create polls with time windows (start/end timestamps)
- Initialize candidates for each poll
- Cast votes with time validation
- PDA-based accounts for deterministic addressing

## Program ID

`E97dyFXvyN1Xh9j7DPKisQ8R1a9K5eD2GKdNkvcu8fYn`

## Instructions

### init_poll

Create a new poll.

| Parameter     | Type     | Description            |
|---------------|----------|------------------------|
| `poll_id`     | `u64`    | Unique poll identifier |
| `start`       | `u64`    | Voting start timestamp |
| `end`         | `u64`    | Voting end timestamp   |
| `name`        | `String` | Poll name (max 32)     |
| `description` | `String` | Poll description (max 280) |

### initialize_candidate

Add a candidate to an existing poll.

| Parameter     | Type     | Description                  |
|---------------|----------|------------------------------|
| `poll_id`     | `u64`    | Poll identifier              |
| `candidate`   | `String` | Candidate name (max 32)      |

### vote

Cast a vote for a candidate.

| Parameter     | Type     | Description                  |
|---------------|----------|------------------------------|
| `poll_id`     | `u64`    | Poll identifier              |
| `candidate`   | `String` | Candidate name to vote for   |

## Accounts

### PollAccount

| Field               | Type     | Description                |
|---------------------|----------|----------------------------|
| `poll_name`         | `String` | Poll name                  |
| `poll_description`  | `String` | Poll description           |
| `poll_voting_start` | `u64`    | Voting start timestamp     |
| `poll_voting_end`   | `u64`    | Voting end timestamp       |
| `poll_options_index`| `u64`    | Number of candidates       |

### CandidateAccount

| Field              | Type     | Description                |
|--------------------|----------|----------------------------|
| `candidate_name`   | `String` | Candidate name             |
| `candidate_votes`  | `u64`    | Vote count                 |

## PDA Seeds

**PollAccount**: `["poll", poll_id.to_le_bytes()]`

**CandidateAccount**: `[poll_id.to_le_bytes(), candidate.as_bytes()]`

## Error Codes

| Error Code        | Code | Description                  |
|-------------------|------|------------------------------|
| `VotingNotStarted`| 6000 | Voting has not started yet   |
| `VotingEnded`     | 6001 | Voting has ended             |

## Development

### Prerequisites

- Rust 1.89.0 (`rustup toolchain install 1.89.0`)
- Solana CLI 3.x
- Anchor 0.32.1
- Node.js + Yarn

### Build

```bash
anchor build
```

### Test

TypeScript tests:
```bash
anchor test
```

Rust tests (LiteSVM):
```bash
cargo test --package voting
```

### Deploy

```bash
anchor deploy --provider.cluster devnet
```

## Project Structure

```
programs/voting/
├── src/
│   └── lib.rs          # Program source
├── idls/
│   └── voting.json     # IDL file
└── tests/
    └── litesvm.rs      # Rust unit tests

tests/                  # TypeScript e2e tests
app/                    # Frontend application
```
