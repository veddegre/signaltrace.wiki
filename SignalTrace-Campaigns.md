## Overview

SignalTrace campaigns provide a way to group tracking tokens into a single operational context, allowing you to monitor activity, correlate events, and respond faster.

At its core, SignalTrace uses lightweight digital tripwires that trigger alerts when accessed.

A campaign builds on this idea by allowing multiple tokens to roll up into a single investigation or scenario.

## What is a Campaign?

A campaign is a logical grouping of tokens used to track a specific activity, such as:

- phishing simulations
- insider threat monitoring
- credential exposure detection
- incident response investigations

Each token inside a campaign acts as a tripwire. If triggered, it contributes to the campaign’s overall visibility.

## Why Campaigns Matter

Without campaigns:

- tokens are isolated
- activity is fragmented
- correlation is manual

With campaigns:

- activity is centralized
- detection becomes contextual
- response becomes faster

## Data Model

### Campaign

| Field | Description |
|------|-------------|
| id | Unique identifier |
| name | Campaign name |
| description | Optional context |
| created_at | Creation timestamp |
| webhook_enabled | Enables campaign-level webhook fallback |

### Token (within a campaign)

| Field | Description |
|------|-------------|
| token | Unique path or identifier |
| destination | Redirect or tracking target |
| type | link or pixel |
| campaign_id | Associated campaign |
| active | Enabled/disabled |
| include_in_token_webhook | Token-level webhook flag |

## Token Types

SignalTrace currently supports:

### Link Tokens

- Standard redirect-based tracking
- Triggered when a user clicks a link

### Pixel Tokens

- Invisible tracking image
- Triggered when loaded in supported contexts

## Campaign Dashboard

Each campaign provides:

- total tokens
- total hits
- unique visitors
- first hit / last hit
- aggregated activity feed

This allows you to:

- quickly identify engagement
- track spread
- detect anomalies

## Activity Filtering

When viewing a campaign:

- the activity feed is filtered to only tokens in that campaign
- dashboard panels reflect campaign scope

This enables:

- focused investigations
- reduced noise
- clearer attribution

## Webhook Behavior

SignalTrace supports hierarchical webhook logic:

### Token-level webhook

- fires when a specific token is triggered

### Campaign-level webhook

- acts as a fallback when a token in the campaign is triggered and the token itself is not opted in

### Priority Logic

    IF token webhook enabled -> use token webhook
    ELSE IF campaign webhook enabled -> use token webhook path as fallback

This ensures:

- flexibility at the token level
- consistency at the campaign level
- a single webhook transport path

## Example Use Case

### Phishing Simulation

1. Create campaign: Q1 Security Awareness
2. Generate tokens:
   - `/hr-policy-update`
   - `/benefits-review`
   - pixel in email body
3. Send emails to users
4. Monitor:
   - who clicked
   - when
   - from where
5. Receive webhook alerts for engagement

## Security Considerations

- Tokens should be placed where attackers would realistically look
- Avoid placing tokens where legitimate users will trigger them
- Each token should be unique per placement

## Demo Mode Protections

SignalTrace includes safeguards to prevent misuse:

- restricted webhook behavior
- controlled token usage
- prevention of abuse as an attack platform

This helps ensure the app cannot be used as a launching point for live abuse.

## Summary

Campaigns transform SignalTrace from a collection of individual tokens into a more cohesive detection system.

They provide:

- structure
- visibility
- context

And most importantly:

- faster detection when something goes wrong