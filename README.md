# Apache Spark Installation on Windows

## Prerequisites

* Java Development Kit (JDK) 8 or later installed and configured.
* Windows 10 or later.
* Optional: Hadoop `winutils.exe` matching your Hadoop version.

## Installation Steps

1. Download the latest pre-built Apache Spark package from the official Apache Spark website.
2. Extract the archive to a convenient location, such as `C:\spark`.
3. Set the `SPARK_HOME` environment variable to the Spark installation directory.
4. Add `%SPARK_HOME%\bin` to the `Path` environment variable.
5. Verify that `JAVA_HOME` points to your JDK installation.
6. Open a new Command Prompt and run `spark-shell`. If the Spark shell starts successfully, the installation is complete.

## Verifying the Installation

Execute the following command:

```bash
spark-submit --version
```

The command should display the installed Spark version and build information.

## Troubleshooting

* Ensure `JAVA_HOME` and `SPARK_HOME` are set correctly.
* Restart the terminal after modifying environment variables.
* If permission or Hadoop-related errors occur, install the appropriate `winutils.exe`.

You are now ready to develop and run Apache Spark applications on Windows.
