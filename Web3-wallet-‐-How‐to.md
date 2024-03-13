# Web3 wallet

## Introduction

Web3 refers to the new era of the internet, the decentralised web, where users are the owners of their identities. In this new era transparency and security of operations are secured through the usage of blockchain technology, a core part of Web3. To get access to the decentralised internet i.e. Web3, users need to acquire new decentralised identities. These identities consist of a pair of cryptographic keys according to the [public key encryption](https://brilliant.org/wiki/public-key-cryptography/) concepts. Users have a public key, that acts like their identity in the decentralised world. You can think of it like a web3 username. Other users can use it to send them assets. They can have access to these assets using their private key that only they know and should be kept secret at all times. In case a user "loses" their private key, access to their wallet is lost forever. <br> <br>
Web3 wallets (or digital wallets) are pieces of software that hold information about the user's public and private key. This way they allow users to interact with web3 and consequently blockchain networks. Therefore, web3 wallets can give you access to your blockchain-based funds, like cryptocurrency assets, or NFTs. 
Under the context of XR2Learn a popular and widely spread browser-based wallet is used to allow easy access to the platform's blockchain functionalities, namely MetaMask. Over the following sections you will learn how to install and configure it.
## MetaMask

### Installation
To install MetaMask visit [https://metamask.io/download/](https://metamask.io/download/). It is a browser extension and supports the following browsers:
- Chrome
- Firefox
- Brave
- Opera
- Edge<br>

If your browser is supported, you can proceed with the installation of MetaMask.
After successful installation, you should be able to see the extension on your browser with the red fox icon, similarly as in the following figure.<br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/56fd1b09-1a2a-4994-8b47-cd5d108fa820)<br>
*Figure 1 Metamask Extension*<br><br>
For the next step open the extension to proceed with the account creation and the configuration.


### Configuration
Opening the extension you should be greeted by the "Let's get started page". To proceed you should click on the checkbox to agree with the Terms of use of MetaMask and press the button "Create a new wallet". <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/f1cddc9c-f6f4-4f4d-9b5b-3a2981621dc9)<br>
*Figure 2 Let's get started page*<br><br>
Afterwards you are prompted to choose the level of security you prefer for your wallet. Choosing the most secure option will add an extra step in the process but it will enable you to recover your wallet through setting up a Secret Recovery Phrase that consists of a series of random words. You should save the Secret Recovery Phrase through a method of your choosing, and after verifying it you should have successfully created your wallet. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/42a63526-76c0-411b-8e82-c1e8fba6e5fa)<br>
*Figure 2 Successful wallet creation*<br><br>

#### XR2Learn blockchain networks
XR2Learn supports two blockchain networks, [Ethereum](https://ethereum.org/en/what-is-ethereum/) and [Polygon](https://docs.polygon.technology/pos/).  Ethereum is the most decentralised blockchain network with the largest user-base, so it can be a good choice for those who want  their assets to have the biggest reach, but it is accompanied by rather large costs. Polygon on other hand, is a network based on Ethereum that improved the aspects of speed and cost, so it is more accessible cost-wise. <br>
In XR2Learn the choice is yours according to the needs of your project. In the following subsections you will learn how to configure Ethereum and Polygon in your new wallet. <br>
**Note:** Within the scope of the project we don't use the mainnets of these networks but chains that behave exactly like the main networks but do not relate real costs and are used to test the functionality, these are called **testnets**. Therefore, the assets you may acquire in the following section do not hold real value, but you can use them to have access to the full extend of XR2Learn's functionalities.

##### Setting Up - Polygon
Opening MetaMask you should see your account information. By default the wallet is connected to the Ethereum Mainnet. For the next step we will configure the test network of Polygon called **Mumbai**. First, on the top left of the wallet, click to expand the list of networks, as pointed in the following figure.<br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/a56a47d7-e6a1-4192-b238-e5282185a59d)<br>
*Figure 3 Select a network*<br><br>
Then, toggle "Show test networks" to enable it and press on the "Add network" button. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/caf9fb8c-3730-40a4-aaed-526e825f97a3)<br>
*Figure 4 Add network*<br><br>
Go the bottom of the page and select the option to "Add a network manually". <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/b4dab5d9-bc89-4140-9133-b1550c4432c6)<br>
*Figure 5 Add a network manually*<br><br>
You should  be able to see a form requesting information about the network. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/71cd941d-c52b-4dea-a96a-f483ff0bcb80)<br>
*Figure 6 Configuration Form*<br><br>
Fill the information according to the table below: <br>
|  Field | Value   |
|---|---|
| **Network name**  | Mumbai   |
| **New RPC URL**  |  https://polygon-mumbai-pokt.nodies.app |
| **Chain ID**   | 80001  |
| **Currency symbol**  | MATIC  |
| **Block explorer URL** | https://mumbai.polygonscan.com/ | <br>

*Table 1 Polygon Testnet Information*<br><br>
After filling in the information press "Save" and you should see a notification informing you that the network was added successfully. If you press the option "Switch to Mumbai" the wallet main page will display information about the assets you have in this network. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/e8b9b8b8-b8ba-4154-942f-71eac825d9a1)<br>
*Figure 7 Network Added Successfully*<br><br>

##### Setting up - Ethereum

To configure the Ethereum's testnet, namely **Sepolia**, expand once more the networks list from the wallet's main page as depicted in Figure 2. You should ensure that the option to show test networks is enabled, and you can scroll down to find "Sepolia" or search it in the search bar. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/613e7c9f-9f46-4656-9a86-01da32aedd60)<br>
*Figure 8 Sepolia Network*<br><br>
This network is pre-configured by MetaMask, so you should be able to use it directly after selecting it.

### Getting funds

In this step you will be able to get testnet funds that are required to perform operations such as the NFT creation and buying. 
To get started you will need to copy your account address from MetaMask (i.e. your public key). Open your Metamask wallet and copy your address as depicted in figure 9. <br><br>
![image](https://github.com/XR2Learn/.github/assets/39601536/40db0efe-af4c-44e3-a89a-c7b0d663b76f)<br>
*Figure 9 MetaMask Account Address*<br><br>
 In the table below you will find a list of sites to get access to testnet assets. Visiting these sites you can paste your account address and request to get funds. Usually these services allow you to make requests once per day. However, the amount you get should be sufficient to interact within the XR2Learn Marketplace.<br><br>

| Mumbai                                         | Sepolia                                          |
|------------------------------------------------|--------------------------------------------------|
| https://www.alchemy.com/faucets/polygon-mumbai | https://www.alchemy.com/faucets/ethereum-sepolia |
| https://faucet.polygon.technology/             | https://sepolia-faucet.pk910.de/                 |
| https://faucet.quicknode.com/polygon/mumbai    | https://www.infura.io/faucet/sepolia             |

*Table 2 Testnet Faucets*








