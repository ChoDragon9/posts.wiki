```json
{
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint"],
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
  ],
  "overrides": [
    {
      "files": ["**/global.d.ts"],
      "rules": {
        "@typescript-eslint/naming-convention": [
          "error",
          {
            "selector": ["typeAlias", "interface"],
            "format": ["PascalCase"],
            "prefix": ["T"]
          }
        ]
      }
    },
    {
      "files": ["**/dto.d.ts"],
      "rules": {
        "@typescript-eslint/naming-convention": [
          "error",
          {
            "selector": ["typeAlias", "interface"],
            "format": ["PascalCase"],
            "suffix": ["Output"]
          }
        ]
      }
    }
  ]
}

```