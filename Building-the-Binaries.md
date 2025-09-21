## To create the binaries for Windows, Linux and Mac

1. Run `mvn clean package -P product` in the Archi sources top-level folder
2. Products are exported in sub-directories of `com.archimatetool.editor.product/target/products/com.archimatetool.editor.product`

Caveats:
- The generated `Info.plist` file for Mac is not the same as the `Info.plist` that ships with Archi
- The generated Mac bundle is not signed or notarised
- The generated Windows executable is not signed
- Documentation and other artefacts that ship with Archi are not generated in the public build
- Embedded JREs that ship with Archi are not included