```
Invalid options object. Dev Server has been initialized using an options object that does not match the API schema.
 - options.allowedHosts[0] should be a non-empty string.
```

[invalid-options-object-dev-server-has-been-initialized-using-an-options-object](https://stackoverflow.com/questions/70374005/invalid-options-object-dev-server-has-been-initialized-using-an-options-object)

### add StoryBook to Available Scripts

In the project directory, you can run:

## `npm run build-storybook`

```bash
# Creat React App
#  npx create-react-app tmx --template typescript
# change directory to tmx
cd tmx
# open in VS Code
code .
# Initialize Storybook:
npx sb init
```

change `output` directory to `docs` in **`package.json`**  

  ```json
  {
    "build-storybook": "build-storybook -o docs -s public"
    }
  ```  

5. Reference-style:  
![alt text][demo07]  
1. Reference-style:  
![alt text][demo05]  
1. Reference-style:  
![alt text][demo06]  

 ```bash
# Run Storybook:
npm run storybook
# Build StoryBook:
# npm run build-storybook
```

## add dark theme by creating **`.storybook/manager.js`**

![alt text][demo08]

[demo05]: public/images/ReadMe/StoryBookDevDeps.png "Logo Title Text 2"
[demo06]: public/images/ReadMe/StoryBookOverRides.png "Logo Title Text 2"
[demo07]: public/images/ReadMe/StoryBookScripts.png "Logo Title Text 2"
[demo08]: public/images/ReadMe/StroyBookThemeManager.png "Logo Title Text 2"
[demo09]: public/images/ReadMe/APIreferrers.png "Logo Title Text 2"
[demo10]: public/images/ReadMe/APIServices.png "Logo Title Text 2"
<!-- [demo10]: public/images/ReadMe/APIServices.png "Logo Title Text 2" -->
