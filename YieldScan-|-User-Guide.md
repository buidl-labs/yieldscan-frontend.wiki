# Instructions

## Pre-requisites

- [PolkadotJS browser extension](https://chrome.google.com/webstore/detail/polkadot%7Bjs%7D-extension/mopnmbcafieddcagagdcbnhejhlodfdd)
- A Kusama Network account with some KSM tokens - [How to create an Account using PolkadotJS Browser Extension](https://wiki.polkadot.network/docs/en/learn-account-generation#polkadotjs-browser-plugin)

## First-time nominators

### Step 1 - Calculating your expected returns

![YieldScan Returns Calculator View](https://i.ibb.co/pRP8dMz/Screenshot-2020-07-20-at-6-18-56-PM.png)

Head to YieldScan's returns calculator page on https://yieldscan.onrender.com/reward-calculator. Here, you will see inputs for:

1. **Staking Amount** - Enter your budget in KSM here.
2. **Risk Preference** - Select a risk level that you're comfortable with. If you're unsure, select "medium" risk.
3. **Time Period** - Enter the amount of time you want to see the returns for. For example, if you want to see the annual returns, enter 12 in the input and select "months" from the dropdown.
4. **Compound Rewards switch** - Selecting "Yes" as the option will allow you to earn more rewards, however this will also lock your rewards for 28 eras which is roughly 7 days on Kusama and 28 days on Polkadot.

**NOTE:** If you select "Yes" for compound rewards switch, you will have to claim your rewards often to see better results. This is because your rewards aren't used for staking until they are claimed.

### Step 2 - Connecting PolkadotJS wallet

- Once you're satisfied with your inputs and the returns, click either on the "Connect Wallet" button on the navbar or "Connect Wallet to Stake" button on the "Expected Returns" card.

    This will open up a popup asking you to connect your wallet as shown in the screenshot below.
    
    ![PolkadotJS Wallet Connection popup](https://i.ibb.co/mXd1v7k/Screenshot-2020-07-20-at-6-18-42-PM.png)

- Click on "Connect my wallet" button. This will pull up all your accounts from the wallet as shown in the screenshot below.

    ![PolkadotJS User Accounts Popup](https://i.ibb.co/GtHTTzQ/Screenshot-2020-07-20-at-6-41-24-PM.png)

- Select the account you want to use for nominating and click proceed.

**NOTE:** It might take a few minutes to load after clicking proceed.

### Step 3 - Confirmation

- Once your account is connected, you can click the "Stake" button to proceed to the confirmation page. Please make sure you understand the risks involved with staking before you proceed further. If you understand the risks, then simple click on the "Agree and Confirm" button to proceed.

    ![Confirmation Page](https://i.ibb.co/kq1jSLx/Screenshot-2020-07-20-at-6-46-01-PM.png)

### Step 4 - Reward destination selection

The account that you select in this step is where your rewards will be deposited when you claim them.

#### Case 1 - If you set "Compound Rewards" to "Yes"

- Simply, click the proceed button to move to the Payment Step.

#### Case 2 - If you set "Compound Rewards" to "No"

![Reward destination step](https://i.ibb.co/YdWcrLL/Screenshot-2020-07-20-at-6-55-34-PM.png)

- Here, you have the option to choose between **Stash** and **Controller**. If you don't understand these terms then simply proceed with the default selection.

- If you understand the concept of **Stash** and **Controller** and plan to use distinct **Stash** and **Controller** accounts, choose the option that you prefer and click proceed.

### Step 5 - Payment

![Payment Step](https://i.ibb.co/0tdfgfT/Screenshot-2020-07-20-at-7-02-27-PM.png)

#### Case 1 - If you want to use the same stash and controller account or don't understand these terms

- Simply click the "Transact and Stake" button to become a nominator.

#### Case 2 - If you want to use distinct stash and controller accounts

- Click on the text that says "Edit controller"
- This will pull all accounts from your wallet as shown in the screenshot below:
    ![Edit Controller - Payment](https://i.ibb.co/wpgT2vJ/Screenshot-2020-07-20-at-7-03-28-PM.png)

- Select the account that you want to use as the controller

    **NOTE:** The controller account must be an account which isn't being used as a stash and which isn't already paired as a controller with another stash.

    ![Controller selected - Payment](https://i.ibb.co/dQ8VfXG/Screenshot-2020-07-20-at-7-08-02-PM.png)

- Finally, click on "Transact and Stake" button to start nominating.

🎉  Congratulations! Now you're an active nominator on the network.

## Existing nominators

- The overview tab serves as you staking dashboard and monitor. Here you can see your:
    - Active validators
    - Estimated returns per era
    - Your past earnings for 84 eras
    - Staked amount (a.k.a. bonded amount)
    - Unlocking amount (a.k.a. unbonding amount)

![Overview tab](https://i.ibb.co/ctCQ80S/Screenshot-2020-07-20-at-7-11-58-PM.png)

- You can bond more funds by clicking the "+" sign on the left-most card which says "Staked" and displayed you currently staked (or bonded) amount. This opens a opens a popup as shown below:

![Bond more funds popup](https://i.ibb.co/p2NtBKx/Screenshot-2020-07-20-at-7-12-30-PM.png)

- Simply enter the amount you by which you want to increase your stake and click confirm.

- For unbonding funds, you can click on the "-" sign on the left-most card which says "Staked" and displayed you currently staked (or bonded) amount. This opens a opens a popup as shown below:

![Unbond funds popup](https://i.ibb.co/XZw4cLq/Screenshot-2020-07-20-at-7-12-45-PM.png)

- Simply enter the amount you by which you want to decrease your stake and click confirm.

- For changing your nominations, simply click on the "Edit Validators" button and it will open the following popup:

![Change nominations popup](https://i.ibb.co/529PMNx/Screenshot-2020-07-20-at-7-13-38-PM.png)

- Click on the candidate validators on the left half of the popup to select them. The right half of the popup displays your selections. Once satisfied with your selection validators, simply click the "Confirm Edit" button to change your nominations.

- For changing your rewards destination, click on the "Payment destination" button on the right-most card which says "Earnings". This will open up the following popup:

#### Case 1 - If you want to set "Compound Rewards" to "Yes"

![Payment destination popup - compounding on](https://i.ibb.co/LgGFSMt/Screenshot-2020-07-20-at-7-13-01-PM.png)

- Simply, click the update button to make the change.

#### Case 2 - If you want to set "Compound Rewards" to "No"

![Payment destination popup - compounding off](https://i.ibb.co/R45SC4P/Screenshot-2020-07-20-at-7-13-10-PM.png)

- Here, you have the option to choose between **Stash** and **Controller**. If you don't understand these terms then simply select **stash**.

- If you understand the concept of **Stash** and **Controller** and plan to use distinct **Stash** and **Controller** accounts, choose the option that you prefer and click update.


## Validators

For validators that want to edit their off-chain information on our platform:

### Step 1 - Open your profile on YieldScan

To open your profile, there are 2 ways:

1. Either simply visit `https://yieldscan.onrender.com/validator-profile/<insert-your-address>`.
2. Visit https://yieldscan.onrender.com/validators to find your node and click on "View profile". This will open your profile in a new tab.

### Step 2 - Authentication with PolkadotJS wallet

- Ensure that you have the account, whose info you want to edit, already imported to your browser extension.
- Connect your wallet either by clicking the "Connect wallet" button on the navbar or by clicking the text below the display name which reads "Own this profile? Connect Wallet now to verify". This will open a popup for connecting to PolkadotJS wallet.
- Click on "Connect my wallet". This will pull all your accounts from the PolkadotJS extension.
- Select the account for which you want to update the information and simply click on the text below the display name which reads "Edit profile".
- You can add, remove or update team members info and add a short bio for your account.

## Council members

For council members that want to edit their off-chain information on our platform:

### Step 1 - Open your profile on YieldScan

To open your profile, there are 2 ways:

1. Either simply visit `https://yieldscan.onrender.com/council-member-profile/<insert-your-address>`.
2. Visit https://yieldscan.onrender.com/council-members to find your account and click on "View profile". This will open your profile in a new tab.

### Step 2 - Authentication with PolkadotJS wallet

- Ensure that you have the account, whose info you want to edit, already imported to your browser extension.
- Connect your wallet either by clicking the "Connect wallet" button on the navbar or by clicking the text below the display name which reads "Own this profile? Connect Wallet now to verify". This will open a popup for connecting to PolkadotJS wallet.
- Click on "Connect my wallet". This will pull all your accounts from the PolkadotJS extension.
- Select the account for which you want to update the information and simply click on the text below the display name which reads "Edit profile".
- You can add, remove or update team members info and add a short bio for your account.