# My Plush Tycoon Doc
## Avatar Size
I recommended changing the size of Character to 6.3 studs.
For this go into File > Avatar Settings

<img width="549" height="646" alt="image" src="https://github.com/user-attachments/assets/f50b5c82-dd85-4c83-beba-38b34106bb60" />

## Admin
For open admin console you need to press "F3" this hotkey can be changed in StarterPlayer > StarterPlayerScripts > CMDr
To add your self as an admin just add your roblox UserId into Users (ModuleScript).

<img width="214" height="135" alt="image" src="https://github.com/user-attachments/assets/d22917bf-001e-40f2-8da6-a63b12dac340" />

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
