---
title: Node providers
---

## Public RPC

The public RPC nodes at `node.mainnet.etherlink.com` and `https://node.shadownet.etherlink.com` are intended for use within user wallets such as MetaMask and for dApps wanting to test out API access to Etherlink EVM<!--TEVM--> within the rate limits listed below.
For higher limits you must [run your own node](/network/evm-nodes) or subscribe to an API plan offered by a commercial RPC node provider.

### Current restrictions

<table class="customTableContainer fullWidthTable">
  <thead>
    <tr>
      <th>Item</th>
      <th>Restriction</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Request rate limits</td>
      <td>1000 requests per minute</td>
    </tr>
    <tr>
      <td>`eth_getLogs`</td>
      <td>Block range: max 500 blocks<br />Max number of logs returned: 5,000</td>
    </tr>
  </tbody>
</table>

:::warning
These restrictions are kept under frequent review and may be updated without notice.
:::

## Commercial RPC Providers

If you don't want to deploy and manage your own EVM node<!--TXN-->, or if you require features or rate limits higher than the public nodes, these companies offer a wide range of free and paid plans:

- Ankr: See https://www.ankr.com/web3-api/chains-list/etherlink/
- BlockPI: See https://blockpi.io/chain/etherlink
- Chainstack: See https://chainstack.com/build-better-with-etherlink/
- Dwellir: See https://www.dwellir.com/networks/etherlink
- Spectrum: See https://spectrumnodes.com/
- SwiftNodes: See https://swiftnodes.io/etherlink-rpc
- Zeeve: See https://www.zeeve.io/blockchain-protocols/deploy-etherlink-node/
- Ankr: See https://www.ankr.com/web3-api/chains-list/etherlink/
- BlockPI: See https://blockpi.io/chain/etherlink
- Chainstack: See https://chainstack.com/build-better-with-etherlink/
- dRPC: See https://drpc.org/chainlist/etherlink-mainnet-rpc
- Dwellir: See https://www.dwellir.com/networks/etherlink
- Spectrum: See https://spectrumnodes.com/
- SwiftNodes: See https://swiftnodes.io/etherlink-rpc
- Zeeve: See https://www.zeeve.io/blockchain-protocols/deploy-etherlink-node/

You may compare the latency of these endpoints based on live benchmarks (p50/p90/p99, 3 regions, updated every 60 s): [OpenChainBench Etherlink RPC](https://openchainbench.com/benchmarks/etherlink-rpc)

To spread requests across several of these providers, you can run [eRPC](https://github.com/erpc/erpc), an open-source RPC proxy that you host yourself. It adds failover between providers, retries, a response cache, and rate limiting. For setup, see the [eRPC documentation](https://docs.erpc.cloud).
