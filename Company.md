This plugin allows you to create companies.
To perform any company action you need the command ```/country <category>```.
<br>
Depending on the category parameter, different behaviour will occur.

## Commands
| Category              | Format | Description |
| :---------------- | :------ | ----: |
| guide        |  ```/company guide ```  | Get a simple high level guide about company management |
| create        |  ```/company create <name> <stockname> ```  | Create a company (might cost a certain creation fee) |
| info        |  ```/company info <stockname> ```  | Retrieve information about the company |
| sharetop        |  ```/company sharetop <stockname> ```  | Get a ranking of share owners absed on the amount of company shares they have |
| give        |  ```/company give <stockname> <amount> ```  | Give money to the specified company |
| pay        |  ```/company pay <stockname> <playername> <amount> ```  | Pay a player from the company balance |
| baltop        |  ```/company baltop ```  | Get a company ranking based on its value |
| buy        |  ```/company buy <stockname> <amount> ```  | Buy shares of the specified company |
| sell        |  ```/company sell <stockname> <amount> ```  | Sell shares of the specified company |
| spendable        |  ```/company spendable <stockname> ```  | A company, can not spend its entire value at once, it is limited by 'spendable', this retrieves how much spendable remains. |
| transfer        |  ```/company transfer <stockname> <playername> <amount> ```  | Transfer shares of a company to another player |
| get_support        |  ```/company get_support <stockname> [player_name] ```  | See who the provided player supports as CEO, (neutral refers to current CEO) |
| support        |  ```/company support <stockname> <playername> ```  | Change CEO support to provided player |
| open_trade        |  ```/company open_trade <stockname> [TRUE/FALSE] ```  | Change company open trade status. (Open Trade: players can buy infinite amount of shares) |
| markettop        |  ```/company markettop ```  | Get ranking of companies based on shares available to buy |
| market        |  ```/company market ```  | Open company market buy/sell interface |
| menu        |  ```/company menu ```  | Open company management menu |
| portfolio        |  ```/company portfolio [player] ```  | Get the share portfolio of a player |
| transact        |  ```/company transact <stockname> <target_company> <amount> ```  | Transfer money from a company to another company |
| get_buy_price        |  ```/company get_buy_price <stockname> [amount] ```  | Get the cost for buying the specified shares |
| get_sell_price        |  ```/company get_sell_price <stockname> [amount] ```  | Get the earnings for selling the specified shares |
| send_contract_ctc        |  ```/company send_contract_ctc <owncompany> <othercompany> <amount> <weeks> [reason] ```  | Send a contract request for Company2Company contract |
| sign_contract_ctc       |  ```/company sign_contract_ctc <owncompany> ```  | Sign a contract for Company2Company contract (The signer is paying) |
| send_contract_ctp        |  ```/company send_contract_ctp <othercompany> <amount> <weeks> [reason] ```  | Send a contract request for Company2Player contract |
| sign_contract_ctp       |  ```/company sign_contract_ctp <owncompany> ```  | Sign a contract for Company2Player contract (The signer is paying) |
| send_contract_ptc       |  ```/company send_contract_ptc <owncompany> <player> <amount> <weeks> [reason] ```  | Send a contract request for Player2Company contract |
| sign_contract_ptc       |  ```/company sign_contractptc ```  | Sign a contract for Player2Company contract (The signer is paying) |
| get_contracts <stockname>      |  ```/company get_contracts ```  | Get a list of all pending contracts of a company |
| sharebal (staff only)     |  ```/company sharebal ```  | Get how much the company is valued, purely on share sales |

## Patents
As a company you can design patents for gear. Using a patent and patent upgrades, you can design gear with special abilities.
To later craft this gear, you will need to get a patent Paper. Combine this paper with the patented armor type (in crafting table), now you have some patent armor skeleton. If you add the needed items (based on the patent upgrades), with this skeleton in the crafting table, your wanted gear with special abilities, will be created

## Research
|                 Research Menu                  | Image UI |
| :--: |:-: |
| Companies can produce products. Before they are able to produce, they need to unlock those products. The products that can be unlocked using research depends on the company type. In the company menu, an option exists to go to the research menu. In the research menu you can allocate resources on researching a specific item. Based on the amount of resources alloacted the research will finish faster/slower but it requries a higher/lower cost. Conducting research will cost the company the given amount per hour.  | ![](https://raw.githubusercontent.com/klanting/SignClick/main/images/researchMenuProgress.png) |

