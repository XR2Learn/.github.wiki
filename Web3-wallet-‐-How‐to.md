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
Following the successful installment of the MetaMask browser extension, the following page should open automatically.    
<img width="800" alt="image" src="https://github.com/user-attachments/assets/d0481baa-131f-4c13-858b-d9d2fd6155b1" />      
*Figure 3 - MetaMask greeting page*        

If you already have an existing MetaMask wallet you may go ahead and import it. However, the present tutorial focuses on creating and configuring new wallets.     
To proceed you should click on the "Create a new wallet" button.    

<img width="800" alt="image" src="https://github.com/user-attachments/assets/51778ded-cd44-4bf1-a4fa-db93af848ad5" />    

*Figure 4 - MetaMask registration options*    

MetaMask provides the option to register using your Google or Apple account, or using a **Secret Recovery Phrase**. You may proceed with any of the available methods. The present tutorial will present the last option, using a Secret Recovery Phrase.    

<img width="800" alt="image" src="https://github.com/user-attachments/assets/9f6f5693-d83a-40e3-8dc0-70a188ec095c" />     
  
*Figure 5 - MetaMask password*    

Following this option you will be prompted to create a new password. 
>[!NOTE]
>Please note that the password you are setting will be set only for the specific device and browser you are currently using. Additionally, losing this password will mean that you are going to lose the access to this MetaMask instance. Learn more about the MetaMask passwords and safety practices at [the MetaMask website](https://support.metamask.io/configure/wallet/passwords-and-metamask/)    

Completing the necessary fields, and checking the required box you may now select "Create password" to proceed to the next step of creating your wallet.    

**Secret Recovery Phrase**    
MetaMask uses the option to create a wallet using a Secret Recovery Phrase which is the path we have currently selected. A Secret Recovery Phrase, also called a seed phrase or mnemonic, is a set of words that lets you access and control your crypto wallet. The Secret Recovery Phrase gives access to your entire wallet. Anyone who know the phrase may access your funds, confirm transaction and change information. Caution is necessary to save this phrase permanently and securely.

>[!CAUTION]
>**Critical Security Notice**    
>The Secret Recovery Phrase cannot be restored; if lost, you will lose access to your wallet and its assets forever. If stolen, anyone with the phrase will have full control over your funds. You are the sole party responsible for the secure storage and management of your Secret Recovery Phrase. Please be advised:    
>* No Third-Party Access: Neither XR2Learn nor MetaMask has access to your phrase or the ability to reset it.
>* Zero Liability: Under no circumstances shall XR2Learn or MetaMask be held liable for any loss of funds, unauthorized access, or accidental deletion resulting from improper phrase management.
>* Irreversibility: Blockchain transactions are final. There is no recourse for assets lost due to a compromised or misplaced recovery phrase.    
>
>You alone hold the responsibility for your digital security. Store your phrase offline and never share it with anyone.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7bf4aacf-15c9-444b-a33c-723494ef56e7" />    

*Figure 6 - Save your Secret Recovery Phrase*    
Press "Tap to reveal" and save the secret recovery phrase in a secure way. When ready press "Continue" and then confirm the Secret Recovery Phrase as instructed by MetaMask.    
You should see a success message confirming you have created your wallet. Pressing "Done" you will be redirected to your new and empty main wallet page.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/22768145-c489-4184-940a-6d1993630aac" /> 
<img width="500" alt="image" src="https://github.com/user-attachments/assets/93848130-5d45-4cfb-b676-576d882a11ec" />
   

*Figure 7 - Successful wallet creation*    
    
    
    
#### XR2Learn blockchain networks   

XR2Learn supports two blockchain networks, [Ethereum](https://ethereum.org/en/what-is-ethereum/) and [Polygon](https://docs.polygon.technology/pos/).  Ethereum is the most decentralised blockchain network with the largest user-base, so it can be a good choice for those who want  their assets to have the biggest reach, but it is accompanied by rather large costs. Polygon on other hand, is a network based on Ethereum that improved the aspects of speed and cost, so it is more accessible cost-wise.    

In XR2Learn the choice is yours according to the needs of your project. In the following subsections you will learn how to configure Ethereum and Polygon in your new wallet.     

>[!NOTE] 
>Within the scope of the project we don't use the mainnets of these networks but chains that behave exactly like the main networks but do not relate real costs and are used to test the functionality, these are called **testnets**. Therefore, the assets you may acquire in the following section do not hold real value, but you can use them to have access to the full extend of XR2Learn's functionalities.

##### Setting Up   

Opening MetaMask, you should see your account information. By default, the wallet provides immediate access to a series of networks including the Ethereum Mainnet and the Polygon Mainnet.    
<img width="800" alt="image" src="https://github.com/user-attachments/assets/aa116ee0-5fe2-419d-9d9e-ee406afb437a" />    
   
*Figure 8 - MetaMask Default Networks*    

For the next step, we will need to configure the wallet to display the test networks. Specifically, the testnet of Polygon called **Amoy** and of Ethereum called **Sepolia**. First, on the top right of the wallet, click to expand the options icon. Then, press the "Networks" option to manage the networks displayed.    

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ec1461d7-562d-44ae-98a2-b99aab05900f" /> 
<img width="500" alt="image" src="https://github.com/user-attachments/assets/458d431a-7271-4ef7-afff-20ef23dac2f9" />     

_Figure 9 - Opening the networks overview in Metamask_    

Scrolling down on the "Manage networks" window, at the bottom you will see the "Show test networks" toggle. You will need to enable it to see the already set-up and available test networks. Enabling it you will be able to see the "Sepolia" network in the list.    

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d0072437-0228-451e-b943-fb45debaf522" />    
   
*Figure 10 - MetaMask Tetsnet List*    


To configure Amoy there are two options:
1. Press on the "Add custom network" button. And adding the details of the network as required. You may find the details [here](https://chainlist.org/chain/80002?testnets=true)
2. Automatically add the network by creating an NFT in the XR2Learn Marketplace.      
  

### Getting funds

In this step, you will be able to get testnet funds that are required to perform operations such as the NFT creation and buying.

#### Step 1: Copy your wallet address
 
To get started, you will need to copy your account address from MetaMask (i.e. your public key). Open your MetaMask wallet and copy your Ethereum or Polygon address which can be found in the top left corner of the wallet under "Account 1" as depicted in figure 11.       

<img width="758" height="411" alt="image" src="https://github.com/user-attachments/assets/a94ca57c-079e-49c4-877b-2f81979b10cc" />    
    
*Figure 11 - MetaMask account address displayed in the wallet*      

#### Step 2: Use a testnet faucet

 In Table 1 you will find a list of sites that will allow you get access to testnet assets and they are called "faucets". Visiting these sites, you can paste your Ethereum or Polygon address and request to get funds. Usually, these services allow you to make requests once per day. However, the amount you get should be sufficient to interact within the XR2Learn Marketplace (_see also_: [The XR2Learn Marketplace](https://github.com/XR2Learn/.github/wiki/The-XR2Learn-Marketplace)).    
 

| Amoy (Polygon Testnet)                         | Sepolia (Ethereum Testnet                                         |
|------------------------------------------------|-------------------------------------------------------------------|
| https://faucet.polygon.technology/             | https://cloud.google.com/application/web3/faucet/ethereum/sepolia |
| https://faucet.stakepool.dev.br/amoy           | https://sepolia-faucet.pk910.de/                                  |

*Table 1 - Faucets for the XR2Learn testnets*

>[!TIP]
> To see the amount of testnet funds in your MetaMask wallet, open the top right corner options button > Settings > Developer tools, and enable the option "Show conversion on test networks".






