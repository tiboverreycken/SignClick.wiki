This plugin allows you to create countries.
To perform any country action you need the command ```/country <category>```.
<br>
Depending on the category parameter, different behaviour will occur.

## Categories
| Category              | Format | Description |
| :---------------- | :------ | ----: |
| guide        |  ```/country guide ```  | Get a simple high level guide about country management |
| create        |  ```/country create <country name> [owner] ```  | Make a country |
| bal        |    ```/country bal [country name] ```  | Check how much money the country has |
| pay        |    ```/country pay <player> <amount> ```  | Pay a player as your current country |
| donate        |    ```/country donate [country] <amount> ```  | Give money to a country as a player |
| baltop        |    ```/country baltop ```  | Get a ranking of the top richest countries |
| tax        |    ```/country tax ```  | Change the taxrate of your country |
| invite        |    ```/country invite <player> ```  | Invite a player to your country |
| accept        |    ```/country accept ```  | Accept the country invite |
| kick        |    ```/country kick <player> ```  | Kick a player from your country |
| leave       |    ```/country leave ```  | Leave the country |
| setspawn      |    ```/country setspawn ```  | Set the country spawn to the current location |
| spawn      |    ```/country setspawn ```  | Go to your country spawn |
| add_enforcement      |    ```/country add_enforcement <player> ```  | Mark a player as law enforcement for this country |
| remove_enforcement      |    ```/country remove_enforcement <player> ```  | Remove a player as law enforcement for this country |
| menu      |    ```/country menu ```  | Open the country management menu |
| election      |    ```/country election ```  | Start elections in the country |
| vote      |    ```/country vote ```  | Vote for a political party during elections |

staff only:
| Category              | Format | Description |
| :---------------- | :------ | ----: |
| setowner        |  ```/country setowner <country> <username> ```  | Set a player as the owner of a country |
| removeowner        |  ```/country removeowner <country> <username> ```  | Remove a player as the owner of a country |
| color        |  ```/country color <country> <color> ```  | Change the tab color of players from a country |
| promote        |  ```/country promote <username> ```  | Promote a player from member to owner |
| demote        |  ```/country demote <username> ```  | Demote a player from owner to member |
| remove        |  ```/country remove <country> ```  | Remove a country |
| addmember        |  ```/country addmember <country> <username> ```  | Add a player as a member of a country |
| removemember        |  ```/country removemember <country> <username> ```  | Remove a player as a member of a country |
