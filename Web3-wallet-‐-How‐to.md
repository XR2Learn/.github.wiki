# Web3 wallet

> **Target Audience**: New Users, Developers, Innovators

---

## Introduction

## Web3 and decentralised identities

Web3 refers to the new era of the internet, the decentralised web, where users are the owners of their identities. In this new era transparency and security of operations are secured through the usage of blockchain technology, a core part of Web3. To get access to the decentralised internet i.e. Web3, users need to acquire new decentralised identities. These identities consist of a pair of cryptographic keys according to the [public key encryption](https://brilliant.org/wiki/public-key-cryptography/) concepts. Figure 1 displays the idea behind public key cryptography.   

![IMG_0019](https://github.com/user-attachments/assets/eab8c103-80b3-4600-98a1-2811df5c804a)   

_Figure 1 - Public key cryptography concept_


In Web3, users have a public key, that acts like their identity in the decentralised world. You can think of it like a Web3 username. Other users can use it to send them assets (e.g. cryptocurrency or NFTs). They can have access to these assets using their private key that only they know and should be kept secret at all times. In case a user "loses" their private key, access to their wallet is lost forever.   

> [!WARNING]
> **Security Notice**  
>
> Private keys must remain strictly confidential.    
> **Do not share your private key, seed phrase, or keystore file with anyone** - including project maintainers or support personnel. The XR2Learn team will never ask for such information. Exposure of these credentials may result in permanent loss of assets or account compromise.   
> Store private keys securely and never include them in code, configuration files, or online forms. The XR2Learn team bears no responsibility for losses arising from the mishandling or disclosure of private keys. 


### Web3 wallets 

Web3 wallets (or digital wallets) are pieces of software that hold information about the user's public and private key. This way they allow users to interact with web3 and consequently blockchain networks. Therefore, web3 wallets can give you access to your blockchain-based funds, like cryptocurrency assets, or NFTs.   

Under the context of XR2Learn a popular and widely spread browser-based wallet is used to allow easy access to the platform's blockchain functionalities, namely MetaMask. To understand MetaMask better you may also watch the following short video: [What is MetaMask?](https://www.youtube.com/watch?v=YVgfHZMFFFQ)

Over the following sections you will learn how to install and configure it.

## MetaMask

### Installation
To install MetaMask visit [https://metamask.io/download/](https://metamask.io/download/). It is a browser extension and supports the following browsers:
- Chrome
- Firefox
- Brave
- Opera
- Edge   


If your browser is supported, you can proceed with the installation of MetaMask.
After successful installation, you should be able to see the extension on your browser with the red fox icon, similarly as in the following figure.   

![image](https://github.com/XR2Learn/.github/assets/39601536/56fd1b09-1a2a-4994-8b47-cd5d108fa820)   

*Figure 2 - MetaMask extension in the browser bar*   

For the next step open the extension to proceed with the account creation and the configuration.


### Configuration
Opening the extension you should be greeted by the "Let's get started page". To proceed you should click on the checkbox to agree with the Terms of use of MetaMask and press the button "Create a new wallet".    

![image](https://github.com/XR2Learn/.github/assets/39601536/f1cddc9c-f6f4-4f4d-9b5b-3a2981621dc9)   

*Figure 3 - MetaMask "Let's get started" page*    

Afterwards you are prompted to choose the level of security you prefer for your wallet. Choosing the most secure option will add an extra step in the process but it will enable you to recover your wallet through setting up a Secret Recovery Phrase that consists of a series of random words. You should save the Secret Recovery Phrase through a method of your choosing, and after verifying it you should have successfully created your wallet.     

![image](https://github.com/XR2Learn/.github/assets/39601536/42a63526-76c0-411b-8e82-c1e8fba6e5fa)   

*Figure 4 - Successful wallet creation*    
    


#### XR2Learn blockchain networks   

XR2Learn supports two blockchain networks, [Ethereum](https://ethereum.org/en/what-is-ethereum/) and [Polygon](https://docs.polygon.technology/pos/).  Ethereum is the most decentralised blockchain network with the largest user-base, so it can be a good choice for those who want  their assets to have the biggest reach, but it is accompanied by rather large costs. Polygon on other hand, is a network based on Ethereum that improved the aspects of speed and cost, so it is more accessible cost-wise.    

In XR2Learn the choice is yours according to the needs of your project. In the following subsections you will learn how to configure Ethereum and Polygon in your new wallet.     

**Note:** Within the scope of the project we don't use the mainnets of these networks but chains that behave exactly like the main networks but do not relate real costs and are used to test the functionality, these are called **testnets**. Therefore, the assets you may acquire in the following section do not hold real value, but you can use them to have access to the full extend of XR2Learn's functionalities.

##### Setting Up   

Opening MetaMask, you should see your account information. By default, the wallet is connected to the Ethereum Mainnet. For the next step, we will configure the test network of Polygon called **Amoy**. First, on the top left of the wallet, click to expand the list of networks, as pointed out in the following figure.      

![image](https://github.com/XR2Learn/.github/assets/39601536/a56a47d7-e6a1-4192-b238-e5282185a59d)   

_Figure 5 - Opening the networks overview in Metamask_     

Then, toggle "Show test networks" to enable it and press on the "Add network" button.       

![image](https://github.com/XR2Learn/.github/assets/39601536/caf9fb8c-3730-40a4-aaed-526e825f97a3)   

_Figure 6 - Selecting a network_

The test networks (Sepolia and Amoy) will be automatically added to your network by creating an NFT in the XR2Learn marketplace. No further configuration steps are needed at this stage. 

### Getting funds

In this step, you will be able to get testnet funds that are required to perform operations such as the NFT creation and buying.

#### Step 1: Copy your wallet address
 
To get started, you will need to copy your account address from MetaMask (i.e. your public key). Open your MetaMask wallet and copy your address as depicted in figure 7.       

![image](https://github.com/XR2Learn/.github/assets/39601536/40db0efe-af4c-44e3-a89a-c7b0d663b76f)     
*Figure 7 - MetaMask account address displayed in the wallet*      

#### Step 2: Use a testnet faucet

 In Table 1 you will find a list of sites that will allow you get access to testnet assets and they are called "faucets". Visiting these sites, you can paste your account address and request to get funds. Usually, these services allow you to make requests once per day. However, the amount you get should be sufficient to interact within the XR2Learn Marketplace (_see also_: [The XR2Learn Marketplace](https://github.com/XR2Learn/.github/wiki/The-XR2Learn-Marketplace)).    
 

| Amoy                                           | Sepolia                                                           |
|------------------------------------------------|-------------------------------------------------------------------|
| https://faucet.polygon.technology/             | https://cloud.google.com/application/web3/faucet/ethereum/sepolia |
| https://faucet.stakepool.dev.br/amoy           | https://sepolia-faucet.pk910.de/                                  |

*Table 1 - Faucets for the XR2Learn testnets*








