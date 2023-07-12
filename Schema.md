### const ingredientSchema = new Schema({
    user: {
        type: Schema.Types.ObjectId,
        ref: 'User',
        required: true
    },
    name: {
        type: String,
        required: true
    }
}, {
    timestamps: true
});

### const recipeSchema = new Schema({
    name: {
        type: String,
        required: true
    },
    ingredients: [
        {
            type: Schema.Types.ObjectId,
            ref: 'Ingredient',
            required: true
        }
    ],
    instructions: [
        {
            step: {
                type: Number,
                required: true
            },
            description: {
                type: String,
                required: true
            }
        }
    ],
    notes: [
        {
            type: Schema.Types.ObjectId,
            ref: 'Recipe',
            body: String
        }
    ],
}, {
    timestamps: true
});

### const SavedRecipeSchema = new Schema({
        user: {
            type: Schema.Types.ObjectId,
            ref: "User",
        },
        recipe: {
            type: Object,
            required: true,
            note: {
                type: String,
                default: "",
            }
        },
    },
    {
        timestamps: true,
    }
);

### const userSchema = new Schema(
    {
        username: {
            type: String,
            required: true, 
        },
        email: {
            type: String,
            required: true,
            unique: true, // make sure its unique
        },
        hashedPassword: {
            type: String,
            required: true,
        },
        fridge: [
            {
                type: Schema.Types.ObjectId,
                ref: "Ingredient",
            },
        ],
        savedRecipes: [
            {
                type: Schema.Types.ObjectId,
                ref: "Recipe",
            },
        ],
    },
    {
        timestamps: true,
    }
);