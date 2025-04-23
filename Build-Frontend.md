# Create build file
npm run build

1. Install gh-pages 

npm install --save gh-pages

2. Update package.json

Add these fields:

"homepage": "https://your-username.github.io/your-repo-name",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}

3. Deploy to your github pages

npm run deploy