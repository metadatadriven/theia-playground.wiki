# Using the tree editor

There are two tree editors on npm:
- [theia-tree-editor](https://www.npmjs.com/package/theia-tree-editor) DO NOT USE - MOVED TO EMF.CLOUD (see below)
- [@eclipse-emfcloud/theia-tree-editor](https://www.npmjs.com/package/@eclipse-emfcloud/theia-tree-editor)

We are going to use the `@eclipse-emfcloud/theia-tree-editor` which can be installed using the [Yeoman generator](https://github.com/eclipse-theia/generator-theia-extension).

# Steps

1. Start with a new Theia install, or checkout the main branch of this repository
2. Use the generator to `--standalone` install the TreeEditor (NOTE the without the standalone option the generator will try to install Theia which we dont want.. we only want the tree editor added)
```
# NOTE if following fails then see issue 181
# https://github.com/eclipse-theia/generator-theia-extension/issues/181
$ yo theia-extension --standalone
```
3. Run Theia; open a workspace; Open tree-editor using the `Tree Editor > New Example File` menu
4. Follow the [How to build a tree editor](https://eclipsesource.com/blogs/2021/02/03/how-to-build-a-tree-editor-in-eclipse-theia/) blog post and modify the tree-editor
5. ..create a new 'definitions' in the cofeeSchema in `tree-schema.ts` and add it to the CoffeeModel in `tree-model.ts` (see folder structure section below)
6. ..configure the layout of myComponent (create myComponentView in `tree-schema.ts`). ALSO need to add it to the `getUiSchemaForNode` function in `tree-model-service.ts` which is not mentioned in the [How to build a tree editor](https://eclipsesource.com/blogs/2021/02/03/how-to-build-a-tree-editor-in-eclipse-theia/) blog post
7. Note that the tree-editor is activated (opened) with a `.tree` file extension because the frontend-module binds the TreeContribution to OpenHandler, and the TreeContribution has a `canHandle` method defined that checks for the '.tree' extension (note [priority must be >100](https://community.theia-ide.org/t/how-to-default-to-given-openhandler/1523) if there is a built-in opener). 
8. *ALSO* note that the `TreeLabelProviderContribution` has a `canHandle` method too. This provides the label contribution that is used to style `.tree` files in the file navigator

# Branches

[experiment/tree-editor](https://github.com/metadatadriven/theia-playground/tree/experiment/tree-editor)

# Top-tips

- At time of writing there is a [bug](https://github.com/eclipse-theia/generator-theia-extension/issues/181) in the Yeaoman theia-extension generator that has a [workaround](https://github.com/eclipse-theia/generator-theia-extension/issues/181#issuecomment-1824125811)
- The tree-editor is based on (JSON Forms](https://eclipsesource.com/blogs/2021/02/03/how-to-build-a-tree-editor-in-eclipse-theia/). It is worth reading the docs and understanding the Schema and UI Schema for the [examples](https://jsonforms.io/examples/basic)

# Folder structure

The tree-editor generator will create the following folder structure:
```
/tree-editor
├── package.json
├── README.md
├── src
│   └── browser
│       ├── example-file
│       │   ├── example-file-command.ts
│       │   └── example-file-contribution.ts
│       ├── style
│       │   └── editor.css
│       ├── tree
│       │   ├── tree-editor-widget.ts
│       │   ├── tree-label-provider.ts
│       │   ├── tree-model-service.ts <------------- 6.Extend getUiSchemaForNode
│       │   ├── tree-model.ts <--------------------- 5.Add components here
│       │   ├── tree-node-factory.ts
│       │   └── tree-schema.ts <-------------------- 5.Tree Schema and Views
│       ├── tree-contribution.ts <------------------ 8.Label to style in navigator
│       ├── tree-editor-frontend-module.ts
│       └── tree-label-provider-contribution.ts <--- 7.canHandle file extension
└── tsconfig.json
```

# Documentation

- [How to build a tree editor in Eclipse Theia](https://eclipsesource.com/blogs/2021/02/03/how-to-build-a-tree-editor-in-eclipse-theia/) Blog article (10min read)
- [theia-tree-editor](https://github.com/eclipse-emfcloud/theia-tree-editor/blob/master/theia-tree-editor/DOCUMENTATION.MD) GitHub repo technical documentation

# Adapt the tree editor

