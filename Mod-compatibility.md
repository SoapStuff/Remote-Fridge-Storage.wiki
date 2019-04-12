Remote fridge storages makes the following changes:
* Game1.activeClickableMenu is replaced with RemoteFridgeCraftingPage() when the cooking menu is opened
* CraftingRecipe.consumeIngredients is replaced with a modified patched version
* CraftingRecipe.drawRecipeDescription is replaced with a modfied patched version.

To make your mod compatible you need to to create the following interface:
``` cs
public interface IRemoteFridgeApi
    {
        IList<Item> Fridge();
        void UseCustomCraftingMenu(bool enabled = false);
    }
```
