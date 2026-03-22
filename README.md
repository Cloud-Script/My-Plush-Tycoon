## Avatar Size
I recommended changing the size of Character to 6.3 studs.
For this go into File > Avatar Settings

<img width="549" height="646" alt="image" src="https://github.com/user-attachments/assets/f50b5c82-dd85-4c83-beba-38b34106bb60" />

## Admin
For open admin console you need to press "F3" this hotkey can be changed in StarterPlayer > StarterPlayerScripts > CMDr
To add your self as an admin just add your roblox UserId into Users (ModuleScript).

<img width="245" height="131" alt="image" src="https://github.com/user-attachments/assets/019519b4-0871-4003-afa7-da756ab22392" />

```luau
return {
	-- [UserId] = true,
	[-1] = true,
	[UserId] = true,
	[Another userId] = true,
}
```
There is no limit; you just need to add one line each time to add an admin.

## Group Boosts
Make sure to change your group for Group Boosts work, for this go into GameInfo (ModuleScript). And replace GroupId by your own!

<img width="200" height="116" alt="image" src="https://github.com/user-attachments/assets/e520f0fe-62dd-47cf-bc13-b81efe026862" />

## Shop
### Gamepass
For configure gamepass go into Gamepass (ModuleScript)

<img width="291" height="125" alt="image" src="https://github.com/user-attachments/assets/5d4e4b68-6050-4872-9652-48c2895c6798" />

In this module you can find there Name and there ID, replace all those ID by your own GamepassID
You can create Gamepass in your roblox experience settings, and make sure you put them on sale.

<img width="341" height="449" alt="image" src="https://github.com/user-attachments/assets/87b5c43f-e599-4c91-a7da-9748bf581973" />

### Product
For configure product go into Product (ModuleScript)

<img width="240" height="132" alt="image" src="https://github.com/user-attachments/assets/a2ca8337-bb7b-43dc-b6f4-4f6dd5924a4e" />

In this module you can find there Name and there ID, replace all those ID by your own ProductID
You can create Developper Product in your roblox experience settings, and make sure you put them on sale.

<img width="341" height="449" alt="image" src="https://github.com/user-attachments/assets/15518065-d293-4f51-8e41-35dd1bdc240c" />

## Codes
For add codes, go into the Codes (ModuleScript).

<img width="268" height="127" alt="image" src="https://github.com/user-attachments/assets/a82cd7ce-6d7a-42f3-8679-5a1ce0e9f344" />

```luau
return {
	Exemple = {
		Rewards = {
			Money = 1000,
			Gems = 1000,
			Boosts ={
				Money = 1,
				Gems = 1,
			}
		},

		Expired = false,
		Activated = false,
	},

	code1 = {
		Rewards = {
			Money = 123,
			Gems = 123,
		},

		Expired = false,
		Activated = true,
	},

	code2 = {
		Rewards = {
			Money = 123,
		},

		Expired = false,
		Activated = true,
	},
}
```
You can add as many as you want make sure the code is in lower case! (Player can write with any upper case it will work)

### Possible Rewards
For rewards, you can add several, they just need to be from this list:
```luau
Rewards = {
	Money = 123, -- (Amount)
	Gems = 123, -- (Gems)
	Gamepass = {GamepassName, GamepassName}, -- (Gamepass Name need to be in Gamepass Module. Example: Double_Money, Double_Gems)
	Boosts = {BoostName = 1 Amount}, -- You can see in the exemple upper!
},
```

## Add Buttons & Unlockables
First, create the items you want to add to your tycoon.  
For example, we’ll use a crate.

- Place your unlockable where you want it in the map, then move it into:  
  **Workspace > Tycoons > Templates > Unlockables**
- Clone a button (green, or purple if it’s a rebirth unlockable) and place it near your unlockable.
- Make sure the button is inside the **Buttons** folder.

### Unlockables Configuration!
The system works with **attributes** and **tags**.
Your unlockable must have the following attribute:
- **UnlockId**: Set the ID that matches the button (see Button Configuration below).<img width="1082" height="605" alt="image" src="https://github.com/user-attachments/assets/2064e1e1-15f5-4729-8181-58a41f0811d4" />

### Button Configuration!
If you cloned an existing button, it should already have tags and attributes set. You only need to edit them:
- **DisplayName**: The name shown on the button UI.
- **Id**: Must match the unlockable’s ID.
- **Price**: The cost of the button.
- **UnlockId**: Works the same way as the unlockable’s UnlockId. Set it to the ID of the button required to unlock this one.
- The button name in Explorer is not important; I forgot to change it in the screenshot, and it’s only used for easier identification.
<img width="1344" height="605" alt="image" src="https://github.com/user-attachments/assets/ed796462-d58c-4bc6-ad14-8f5227417944" />

### Some others info!
- Each unlockable must have a **unique UnlockId**.
- You can have multiple buttons with the same UnlockId.  
  When one is purchased, all buttons with that UnlockId will appear.
  
- If you want to add an upgrader, dropper, or office NPC, just clone an existing one and edit its attributes; you can also modify the model, but:
  - **Dropper:** Must have a part named **Drop** (this is where the plush will spawn).
  - **Upgrader:** Must have a part named **Hit**.
  - **Office:** Must include an NPC.
  - **Tool:** You must place the tool in **ServerStorage.Gears** and make sure the tool’s attributes match its name.
