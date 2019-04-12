Remote fridge storages makes the following changes:
* Game1.activeClickableMenu is replaced with RemoteFridgeCraftingPage when the cooking menu is opened
* CraftingRecipe.consumeIngredients is replaced with a modified patched version
* CraftingRecipe.drawRecipeDescription is replaced with a modfied patched version.

To make your mod compatible you need to to create the following interface:
``` cs
public interface IRemoteFridgeApi
    {
        IList<Item> Fridge();
        void UseCustomCraftingMenu(bool enabled);
    }
```
And in the places where you query the items from the fridge replace it with the `cs IRemoteFridge.Fridge()` function.
To disable the custom menu from Remote Fridge Storage you can call `cs IRemoteFridge.UseCustomCraftingMenu(false)`