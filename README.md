# Panxo Adapter for Prebid Server

Panxo monetizes AI-referred traffic and AI audiences — users arriving from conversational AI platforms (ChatGPT, Perplexity, Claude, Gemini) and their subsequent browsing sessions — serving display ads through programmatic demand.

This repository contains the Panxo adapter for [Prebid Server](https://github.com/prebid/prebid-server) (Go). It is pending official review ([PR #4723](https://github.com/prebid/prebid-server/pull/4723)). In the meantime, you can add it to your existing Prebid Server build manually.

## Installation

### 1. Copy adapter files

Copy the following files into your Prebid Server source tree:

```
adapters/panxo/panxo.go
adapters/panxo/panxo_test.go
adapters/panxo/panxotest/exemplary/simple-banner.json
adapters/panxo/panxotest/supplemental/bad-params.json
adapters/panxo/panxotest/supplemental/no-bid.json
adapters/panxo/params_test.go
openrtb_ext/imp_panxo.go
static/bidder-info/panxo.yaml
static/bidder-params/panxo.json
```

### 2. Register the bidder

In `openrtb_ext/bidders.go`, add the constant in the iota block (alphabetical order, after `BidderPangle`):

```go
BidderPangle,
BidderPanxo,
BidderPGAMSsp,
```

And in the name map in the same file:

```go
BidderPangle            BidderName = "pangle"
BidderPanxo             BidderName = "panxo"
BidderPGAMSsp           BidderName = "pgamssp"
```

### 3. Register the builder

In `exchange/adapter_builders.go`, add the import:

```go
"github.com/prebid/prebid-server/v4/adapters/panxo"
```

And add the builder entry in the map:

```go
openrtb_ext.BidderPanxo:  panxo.Builder,
```

### 4. Build and test

```bash
go test ./adapters/panxo/... -v
go build ./...
```

## Prebid Server Configuration

```yaml
adapters:
  panxo:
    endpoint: "https://panxo-sys.com/openrtb/2.5/bid"
```

## Client-Side Requirements

The **Panxo RTD Module** (`panxoRtdProvider`) must be configured in Prebid.js on the client side. The RTD module detects AI-referred traffic and injects classification signals that the server-side adapter requires to participate in the auction.

```javascript
pbjs.setConfig({
    realTimeData: {
        auctionDelay: 300,
        dataProviders: [{
            name: 'panxo',
            waitForIt: true,
            params: {
                siteId: 'your-site-id'
            }
        }]
    }
});
```

Without the RTD module, the adapter will not bid.

## Bid Parameters

| Name | Scope | Description | Example | Type |
|------|-------|-------------|---------|------|
| `propertyKey` | required | Property identifier from Panxo dashboard | `'abc123def456'` | `string` |

## Features

- Banner media type (site only)
- GVL ID 1527 (TCF 2.2)
- GPP, USP/CCPA, COPPA support
- Redirect-based user sync
- Price floors support
- First Party Data support

## Getting Started

Register at [app.panxo.ai](https://app.panxo.ai) to obtain your `siteId` (for the RTD module) and `propertyKey` (for the bid adapter).

## Contact

- Email: prebid@panxo.ai
- Website: [panxo.ai](https://panxo.ai)

## License

Apache License 2.0 — same as Prebid Server.
