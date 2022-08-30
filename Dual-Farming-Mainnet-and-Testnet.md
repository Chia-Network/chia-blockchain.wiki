*These instructions are tailored for Linux. A similar approach could likely be followed for MacOS.*

In some cases, you may want to farm the same plots you farm on mainnet on one of the testnets as well, without removing them from mainnet. This is doable with a bit of extra legwork to set up unique ports for the testnet chia installation. 

There are a couple options for setting this up. You can either ensure you have the CHIA_ROOT set to unique values for each instance you want to run, or else run the installations on separate users. These instructions will show setting a specific CHIA_ROOT.

## Set Up Mainnet Installation

For the mainnet installation, we will stick with the default ports and CHIA_ROOT, so these steps are essentially no different than the standard installation instructions [https://github.com/Chia-Network/chia-blockchain/wiki/INSTALL](https://github.com/Chia-Network/chia-blockchain/wiki/INSTALL)

## Set Up Testnet Installation

1. (Optional) Install `yq` to make editing the yaml files easier [https://github.com/mikefarah/yq#install](https://github.com/mikefarah/yq#install)
    1. Alternatively, you can manually edit the ports in config.yaml
2. `export CHIA_ROOT ~/.chia/testnet` 
3. `chia init`
4. `chia configure --testnet true`
5. Edit the file `~/.chia/testnet/config/config.yaml` and set the following fields to the new port values, to not conflict with the mainnet installation. You do not need to use the ports listed below, but these will not conflict with mainnet. Choose any ports you desire as long as they are different than the default values for mainnet.

```bash
yq -i '.daemon_port = 55401' ~/.chia/testnet/config/config.yaml
yq -i '.ui.daemon_port = 55401' ~/.chia/testnet/config/config.yaml

yq -i '.ui.port = 8802' ~/.chia/testnet/config/config.yaml

yq -i '.farmer.port = 8547' ~/.chia/testnet/config/config.yaml
yq -i '.full_node.farmer_peer.port = 8547' ~/.chia/testnet/config/config.yaml
yq -i '.harvester.farmer_peer.port = 8547' ~/.chia/testnet/config/config.yaml

yq -i '.harvester.port = 8548' ~/.chia/testnet/config/config.yaml
yq -i '.farmer.harvester_peer.port = 8548' ~/.chia/testnet/config/config.yaml

yq -i '.wallet.port = 8649' ~/.chia/testnet/config/config.yaml
yq -i '.full_node.wallet_peer.port = 8649' ~/.chia/testnet/config/config.yaml

yq -i '.full_node.rpc_port = 8800' ~/.chia/testnet/config/config.yaml
yq -i '.ui.rpc_port = 8800' ~/.chia/testnet/config/config.yaml

yq -i '.farmer.rpc_port = 8571' ~/.chia/testnet/config/config.yaml

yq -i '.harvester.rpc_port = 8572' ~/.chia/testnet/config/config.yaml

yq -i '.wallet.rpc_port = 9456' ~/.chia/testnet/config/config.yaml
```

6. `chia start farmer`

## Swapping between mainnet and testnet

To swap between running commands for mainnet and running commands for testnet, you need to ensure your `CHIA_ROOT` is set properly before running any commands

- Mainnet: `export CHIA_ROOT=~/.chia/mainnet`
- Testnet: `export CHIA_ROOT=~/.chia/testnet`