# demcp-etherscan-mcp

Serveur MCP perso pour l'API Etherscan V2 multichain avec TA clé API.

## Variable d'environnement (Render)
- `ETHERSCAN_API_KEY` : ta clé gratuite Etherscan (etherscan.io/apis)

## Outils
- `get_native_balance(address, chain)` — solde natif
- `get_transactions(address, chain, limit)` — tx récentes
- `get_token_transfers(address, contract, chain, limit)` — transferts ERC-20
- `get_token_balance(address, contract, chain)` — balanceOf via eth_call (gratuit)
- `get_logs(address, topic0, from_block, to_block, chain)` — logs filtrés
- `get_gas_oracle(chain)` — gas price
- `health()` — état + clé configurée

Chains : ethereum, arbitrum, polygon, bnb, optimism, base, blast, linea.
