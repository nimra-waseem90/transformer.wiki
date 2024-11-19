Eclipse Transformer Project Wiki
Overview
The Eclipse Transformer is a part of the Eclipse Technology top-level project, designed to provide powerful tools and runtime components for transforming Java binaries. This includes individual class files, JARs, and WARs, enabling developers to map changes to Java packages, type names, and related resource names. While the project was initially motivated by the Jakarta EE package renaming issue, it has expanded its scope to accommodate a variety of renaming scenarios, including shading.

Code of Conduct
We adhere to the Eclipse Code of Conduct, which promotes principles of fairness, openness, and inclusion within the community.

Build Status
Continuous Integration (CI) Build: Active
Latest Release: Available on Maven Central
Project License
All materials associated with the Eclipse Transformer are available under the Eclipse Public License 2.0 or the Apache 2.0 License. Users can choose which license to comply with. For more details, please refer to the LICENSE file.

Project Summary
The Eclipse Transformer serves as a generic framework that enables the transformation of various resources (files and archives) based on updates specified in property files. Its key features include:

Resource Transformation: Update target resources based on user-defined rules, including Jakarta package renaming.
Shading: Shade target resources according to user-specified rules, particularly for package renaming.
The framework is extensible, allowing users to define additional transformations by modifying rules data or adding new update actions.

Key Features
Command Line and Java APIs
Java API: Direct invocation of transformer classes within Java code.
Command Line APIs:
TransformerCLI: A generic command line interface that requires user-specified update data.
JakartaTransformerCLI: A specialized command line interface that comes with built-in Jakarta rules data.
Supported Resource Types
The Eclipse Transformer operates on a diverse range of resource types, including:

Simple Resources:
Java class files
OSGi feature manifest files
Properties files
Service loader configuration files
Text files (Java source, XML, TLD, HTML, JSP)
Container Resources:
Directories
Java archives (JAR, WAR, RAR, EAR)
ZIP archives
Use Cases
Primary Use Cases
Simple Resource Transformation: Transform a specific file using the command line interface, creating a modified copy based on property file specifications.
Archive Transformation: Transform an entire archive, including nested archives, using the same specifications.
Directory Transformation: Transform all resources within a specified directory and its subdirectories.
Secondary Use Cases
Classloading Integration: Utilize a Java class action within a custom class loader to transform resources during class loading.
Purpose
The Eclipse Transformer provides tools and runtime components for transforming Java binaries, such as class files, JARs, and WARs. It facilitates the mapping of changes to Java packages, type names, and related resource names, addressing various renaming scenarios, including the Jakarta EE package renaming issue and shading.

Key Features
Resource Transformation: Supports updating Java binaries based on user-defined rules specified in property files.
Shading Support: Allows for package renaming and other modifications to target resources.
Extensibility: Users can define additional transformations by modifying existing rules or adding new update actions.
Command Line and Java APIs: Provides both command line interfaces and Java APIs for easy integration and usage.
 Supported Resource Types
Simple Resources:
Java class files
OSGi feature manifest files
Properties files
Service loader configuration files
Text files (Java source, XML, TLD, HTML, JSP)
Container Resources:
Directories
Java archives (JAR, WAR, RAR, EAR)
ZIP archive
 Use Cases
Simple Resource Transformation: Transforming individual files based on specified rules.
Archive Transformation: Modifying entire archives, including nested files and directories.
Directory Transformation: Processing all resources within a specified directory structure.
Classloading Integration: Transforming resources during class loading via a custom class loader.
 Build and Release
Build Status: Active CI build process.
Latest Release: Available on Maven Central.
Snapshot Artifacts: Available in the Sonatype OSS repository.
