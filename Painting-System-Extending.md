# Modder Documentation

## The Paint Brush
Each paint brush is a technical item in the game, however these paint Brushes don't have a recipe to craft them, only the base paint brush.

To add new colored Pain Brushes download the Sprites From here: [Sprites]() and color them accordingly. These are used for your icons on the unity side.

Next, You will need to create a new .NET 7.0 Class Library (.NET 7.0 is used at the time of writing this and will be updated accordingly)

Next add dependencies for the Eco Reference Assemblies through Nuget (Eco Version 9.7.13 at the time of writing this is the supported version)

Next add a dependency for ElixrMods.Artistry Through Nuget, Be sure to use the Latest release for the most stable version. This will also add a default Reference the ElixrMods.Framework as Artistry depends on this so no need to add it individually.

Once this is done you are ready to get started.

### The Class
First we create a new Class that will inherit the PaintBrushToolItem found inside the EM Artistry

We can then Create the Paintbrush class like So:

```cs
    [Serialized]
    [LocDisplayName("Color Paint Brush")]
    [MaxStackSize(1)]
    [Category("Tool")]
    public partial class ColorPaintBrushItem : PaintBrushToolItem
    {
        public override string Color => "Color";
    }
```

Replace "Color" With the desired Color and you are done! Thats all that is needed to add your new paintbrush!

But the paint brush wont work without paint!

The internal workings of the paint brush makes use of the "Color" String to find its correct paint bucket, so naming is essential

## The Paint Bucket
The paint bucket is setup the same way as the Paint brush but requires a recipe as these are crafted. Below i have a default class and recipe for you to use to implement:

```cs
    [Serialized]
    [Currency]
    [MaxStackSize(100)]
    [LocDisplayName("Black Paint Bucket")]
    public partial class BlackPaintBucketItem : RepairableItem
    {
        public override LocString DisplayDescription => Localizer.DoStr("Black Paint Used for Painting Surfaces.");

        public override IDynamicValue SkilledRepairCost => new ConstantValue(0);
    }

    [RequiresSkill(typeof(PaintingSkill), 4)]
    public partial class BlackPaintBucketRecipe : RecipeFamily, IConfigurableRecipe
    {
        static RecipeDefaultModel Defaults => new()
        {
            ModelType = typeof(BlackPaintBucketRecipe).Name,
            Assembly = typeof(BlackPaintBucketRecipe).AssemblyQualifiedName,
            HiddenName = "Paint Bucket - Black",
            LocalizableName = Localizer.DoStr("Paint Bucket - Black"),
            IngredientList = new()
            {
                new EMIngredient("BlackPaintItem", false, 2, true),
                new EMIngredient("PaintBaseItem", false, 2, true),
                new EMIngredient("EmptyPaintBucketItem", false, 1, true)
            },
            ProductList = new()
            {
                new EMCraftable("BlackPaintBucketItem", 1),
            },
            BaseExperienceOnCraft = 1,
            BaseLabor = 250,
            LaborIsStatic = false,
            BaseCraftTime = 2,
            CraftTimeIsStatic = false,
            CraftingStation = "DyeTableItem",
            RequiredSkillType = typeof(PaintingSkill),
            RequiredSkillLevel = 4,
            IngredientImprovementTalents = typeof(PaintingLavishResourcesTalent),
            SpeedImprovementTalents = new Type[] { typeof(PaintingFocusedSpeedTalent), typeof(PaintingParallelSpeedTalent) },
        };

        static BlackPaintBucketRecipe() { EMRecipeResolver.AddDefaults(Defaults); }

        public BlackPaintBucketRecipe()
        {
            this.Recipes = EMRecipeResolver.Obj.ResolveRecipe(this);
            this.LaborInCalories = EMRecipeResolver.Obj.ResolveLabor(this);
            this.CraftMinutes = EMRecipeResolver.Obj.ResolveCraftMinutes(this);
            this.ExperienceOnCraft = EMRecipeResolver.Obj.ResolveExperience(this);
            this.Initialize(Defaults.LocalizableName, GetType());
            CraftingComponent.AddRecipe(EMRecipeResolver.Obj.ResolveStation(this), this);
        }
    }
```

Simply Change "Black" To your desired Color

You may need to add new "Paints" for this as well, otherwise you can use direct coloring items or a combination of already existing paints to make your color.

We also reccomend keeping the Recipe Structure as because you will need to compile your extension, this will allow server owners to customize the recipe you made for your paint bucket through the EM Configure

## Last Steps

Once you have made all your new additions you can now Build your Class Library, Place the file in the server and test it out!

To find your paintbrush, give yourself a Paint Brush, then right click it to see if it is in the ui.

To test it out you will need some custom colored blocks that match your color, The custom blocks need to match a Special Naming Convention to work with this system which is pretty basic naming:

EG:
Color + Blockname

VioletBrickWallBlock

Aren't colored blocks fun to make! >.>

If you follow this naming with your colored blocks, this system will work. As for How to make sure your blocks do infact work you will need to Make use of the Extension From EM Framework "NBlock" instead of "Block" as the base class.

"NBlock" adds a new "BaseType" to your block which the painting system uses to find its original block, this is used in both color matching and cleaning with the solvent it would look something like this:

```cs
    [Serialized]
    [Wall, Constructed, Solid, BuildRoomMaterialOption]
    [BlockTier(2)]
    [IsForm(typeof(FloorFormType), typeof(BlackBrickItem))]
    public partial class BlackBrickFloorBlock :
        NBlock, IRepresentsItem
    {
        public Type RepresentedItemType => typeof(BlackBrickItem);
        public override Type BaseType => typeof(BrickFloorBlock);
    }
```

Where "BaseType" is its base type of block without coloring.

We do plan to upgrade this system to work without this base type to make this more modder friendly in the future.
