# Welcome to the Azure-Repo Wiki!

## Azure SDK for iOS - Technical Overview

### Repository Information
The Azure SDK for iOS is actively developed to facilitate integration with Azure services in iOS applications. For comprehensive guidance, users should refer to the versioned [developer documentation](https://azure.github.io/azure-sdk-for-ios).

**Note**: This SDK replaces the earlier Azure.iOS offering. Documentation and source code for Azure.iOS can be accessed in the [legacy branch](https://github.com/Azure/azure-sdk-for-ios/tree/legacy).

### Getting Started
Each Azure service is encapsulated in its own library, allowing developers to use only the necessary components rather than a monolithic package. For detailed instructions on specific libraries, consult the *README.md* file in the corresponding project folder within the `/sdk` directory.

### Prerequisites
- **Swift Version**: The client libraries are written in modern Swift 5, requiring Xcode 10.2 or higher.
- **Azure Subscription**: An active [Azure subscription](https://azure.microsoft.com/free/) is necessary to utilize these libraries.

### Available Libraries
Releases of all libraries can be found [here](https://github.com/Azure/azure-sdk-for-ios/releases).

Currently, the following libraries are in beta and comply with the [Azure SDK Design Guidelines for iOS](https://azure.github.io/azure-sdk/ios_introduction.html). These libraries share essential features like HTTP retries, logging, transport protocols, and authentication, allowing for a consistent development experience across different libraries. Learn more about these shared features in the [AzureCore](https://github.com/Azure/azure-sdk-for-ios/blob/main/sdk/core/AzureCore/README.md).

#### Core Library
- [AzureCore](https://github.com/Azure/azure-sdk-for-ios/blob/main/sdk/core/AzureCore/)

**Important**: The SDK is currently in beta, and the API and features may change before general availability. Production use is not currently recommended.

### Installation
To install the Azure client libraries for iOS, the preferred method is [Swift Package Manager](#add-a-package-dependency-with-swift-package-manager). Alternatively, you can integrate using [CocoaPods](#integrate-the-client-libraries-with-cocoapods). Refer to the README file of each library for specific installation instructions.

## Support and Help
- **Issues**: For any issues, file a report via [GitHub Issues](https://github.com/Azure/azure-sdk-for-ios/issues/new/choose).
- **Community Support**: Explore [previous questions](https://stackoverflow.com/questions/tagged/azure+ios) or ask new ones on StackOverflow using the `azure` and `ios` tags.

### Security Reporting
For security vulnerabilities, report them privately to the Microsoft Security Response Center (MSRC) at <secure@microsoft.com>. You should receive a response within 24 hours. If not, follow up via email to ensure your report was received. More information can be found in the [Security TechCenter](https://www.microsoft.com/msrc/faqs-report-an-issue).

## Contributing
To contribute to this repository, see the [contributing guide](https://github.com/Azure/azure-sdk-for-ios/blob/main/CONTRIBUTING.md). Contributions and suggestions are welcome, and most require agreement to a Contributor License Agreement (CLA). For details, visit [CLA Microsoft](https://cla.microsoft.com).

When submitting a pull request, a CLA-bot will guide you through the process. You will only need to do this once across all repositories using our CLA.

This project adheres to the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any questions.

![Impressions](https://azure-sdk-impressions.azurewebsites.net/api/impressions/azure-sdk-for-ios%2FREADME.png)

---

