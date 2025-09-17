## To create the binaries for Windows, Linux and Mac

1. Run `mvn clean package -P product` in the Archi sources folder (top level `pom.xml` file)
1. Products are exported in sub-directories of `com.archimatetool.editor.product/target/products/com.archimatetool.editor.product`

Notes:
- The generated `Info.plist` file for Mac is not the same as the `Info.plist` that ships with Archi
- Documentation and other artefacts that ship with Archi are not generated in this build
- Embedded JREs that ship with Archi are not generated