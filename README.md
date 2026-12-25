# JetBrains plugin
<!-- Plugin description start -->

> The Snyk JetBrains plugin for scanning and fixing vulnerabilities as you develop

## **Scan early, fix as you develop: elevate your security posture**

Integrating security checks early in your development lifecycle helps you pass security reviews seamlessly and avoid expensive fixes down the line.

The Snyk JetBrains plugin allows you to analyze your code, open-source dependencies and Infrastructure as Code (IaC) configurations. With actionable insights directly in your IDE, you can address issues as they arise.

Key features:

* In-line issue highlighting: Security issues are flagged directly within your code, categorized by type and severity for quick identification and resolution.
* Comprehensive scanning: The extension scans for a wide range of security issues, including:
  * [Open Source Security](https://snyk.io/product/open-source-security-management/): Detects vulnerabilities and license issues in both direct and transitive open-source dependencies. Automated fix suggestions simplify remediation. Explore more in the [Snyk Open Source documentation](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-open-source).
  * [Code Security](https://snyk.io/product/snyk-code/): Identifies security vulnerabilities in your custom code. Explore more in the [Snyk Code documentation](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-code).
  * [IaC Security](https://snyk.io/product/infrastructure-as-code-security/): Uncovers configuration issues in your Infrastructure as Code templates (Terraform, Kubernetes, CloudFormation, Azure Resource Manager). Explore more in the [IaC documentation](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-iac).
  * Secrets Security: Detect and prevent secrets from being exposed in your code. Explore more in the [Snyk Secrets](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-secrets) documentation.
* Broad language and framework support: Snyk Open Source and Snyk Code cover a wide array of package managers, programming languages, and frameworks, with ongoing updates to support the latest technologies. For the most up-to-date information on supported languages, package managers, and frameworks, see the [supported language technologies pages](https://docs.snyk.io/supported-languages/supported-languages-package-managers-and-frameworks).

## How to install and set up the extension

> [!NOTE]
>
> Snyk recommends always using the latest version of the JetBrains plugin. For information about the versions of JetBrains supported by the JetBrains plugin, see [Snyk IDE plugins and extensions](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions).

You can use the Snyk JetBrains plugin in the following environments:

* Linux: 386, AMD64, and ARM64
* Linux Alpine: 386 and AMD64
* Windows: 386, AMD64, and ARM64
* MacOS: AMD64 and ARM64

Install the plugin at any time free of charge from the [JetBrains marketplace](https://plugins.jetbrains.com/plugin/10972-snyk-vulnerability-scanner) and use it with any Snyk account, including the Free plan. For more information, see the [IDEA plugin installation guide](https://www.jetbrains.com/help/idea/managing-plugins.html).

When the extension is installed, it automatically downloads the [Snyk CLI](https://docs.snyk.io/developer-tools/snyk-cli/overview), which includes the [Language Server](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions/snyk-language-server).

Continue by following the instructions in the other JetBrains plugin docs:

* [Configuration for the Snyk JetBrains plugin and IDE proxy](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions/jetbrains-plugin/configuration-for-the-snyk-jetbrains-plugin-and-ide-proxy)
* [Authentication for the JetBrains plugin](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions/jetbrains-plugin/authentication-for-the-jetbrains-plugins)
* [JetBrains plugin folder trust](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions/jetbrains-plugin/jetbrains-plugin-folder-trust)
* [Run an analysis with the JetBrains plugin](https://docs.snyk.io/developer-tools/integrations/snyk-ide-plugins-and-extensions/jetbrains-plugin/run-an-analysis-with-the-jetbrains-plugin)
