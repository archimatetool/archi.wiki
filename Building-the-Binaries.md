To create the binaries for Windows, Linux and Mac there are two ways to do this.

## Eclipse Product Export
1. In Eclipse's Package Explorer find the product file, "com.archimatetool.editor.product/archi.product", and open the file in the Eclipse Product Configuration Editor
1. Click on the "Eclipse Product export wizard"

Note that you will have to move some of the files around (especially for the Mac) to get the desired file structure.

## Maven
1. Edit the main "pom.xml" file and uncomment the line `<module>com.archimatetool.editor.product</module>`
1. Run `mvn clean verify`
1. Binaries are exported in a sub-directory of `/com.archimatetool.editor.product/target/products`

Note that you will have to move some of the files around (especially for the Mac) to get the desired file structure.
