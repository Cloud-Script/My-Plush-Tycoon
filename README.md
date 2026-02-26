# My Plush Tycoon Doc
## Avatar Size
I recommended changing the size of Character to 6.3 studs.
For this go into File > Avatar Settings

<img width="549" height="646" alt="image" src="https://github.com/user-attachments/assets/e1f72491-6553-4a79-9ec0-0519b26cfe9c" />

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

<img width="200" height="116" alt="image" src="https://github.com/user-attachments/assets/18379917-fb14-4a61-914f-75b9cb06d456" />

## Shop
### Gamepass
For configure gamepass go into Gamepass (ModuleScript)

<img width="291" height="125" alt="image" src="https://github.com/user-attachments/assets/904b8466-fc4b-4c93-aee0-3ce7bbbe4865" />

In this module you can find there Name and there ID, replace all those ID by your own GamepassID
You can create Gamepass in your roblox experience settings, and make sure you put them on sale.

<img width="341" height="449" alt="image" src="https://github.com/user-attachments/assets/102eb30b-b074-44d6-b66f-a30cb3a902ea" />

### Product
For configure product go into Product (ModuleScript)

<img width="240" height="132" alt="image" src="https://github.com/user-attachments/assets/a16b0bd0-5dbe-43e9-b984-895135111674" />

In this module you can find there Name and there ID, replace all those ID by your own ProductID
You can create Developper Product in your roblox experience settings, and make sure you put them on sale.

<img width="341" height="449" alt="image" src="https://github.com/user-attachments/assets/cf122879-725a-4b66-900f-9859c97c5d5c" />

## Codes
For add codes, go into the Codes (ModuleScript).

<img width="234" height="123" alt="image" src="https://github.com/user-attachments/assets/b4bf7ebc-8735-45f4-820c-3e3d4a2d6ee9" />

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
