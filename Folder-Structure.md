# Project Folder Structure

To contribute to this project, you need to upload your assets following a folder structure guideline, which helps keep the project clean and easy to understand.

## Guidelines

* Store all content in a folder called "Version Folder," which should be placed inside the "Assets" folder and named "v1.0," where "v" stands for "version" and "1.0" is the current version of the game project. Always upload your assets in the latest version folder.
* Organize assets in content/asset-specific folders. Materials should be in folders named "Materials," prefabs in "Prefabs," and scripts in "Scripts" and never anywhere else.
* Always create a subfolder with an appropriate name before uploading your assets. For example, if you want to upload icons related to a shop, create a folder named "ShopIcon" under the "2D Asset" folder. The structure should be as follows:

  > Assets -> v1.0 -> 2D Assets -> ShopIcon

* Create subfolders in the "Scripts" folder and upload related scripts in the same folder. For example:

  > ShopUIController.cs, ShopItemBehaviour.cs, Shop.cs

* If you upload a new asset type that does not exist in the current game project, create a new folder according to the content type.
* There are no restrictions on uploading files in the "Resource" or "Editor" folders if necessary.
* Do not create folders or subfolders that you don't need. This only creates confusion.
* You may add an underscore (_) before the folder name if required.
* Do not put third-party assets in the "Version Folder."
* These are only guidelines, not hard set rules.

## Sample Project Structure

**Assets:**

- v1.0
  - Materials
  - Models
    - *Restaurant.fbx*
    - *3dMap.fbx*
  - Prefabs
    - Shop
      - *ShopItem.prefab*
      - *ShopIngredient.prefab*
      - Variants
        - *ShopIconOnly.prefab*
    - Dummy
  - Scenes
  - Scripts
    - Shop
      - *ShopUIController.cs*
      - *ShopItemBehaviour.cs*
      - Shop.cs
    - Restaurant
      - *RestaurantController.cs*
      - *DishItemController.cs*
      - *Dish.cs*
  - Textures
