# 🚫 The problem with proprietary formats (.RAW, .d, etc.)

LC-Inspector uses mzML files for mass spectrometry analysis. 

mzML is an XML-based, vendor-agnostic file format that can be translated from any major manufacturer’s propriety mass spectrometry raw data file via tools such as MS Convert (ProteoWizard package).

Loading proprietary file formats (Thermo .RAW, Waters .RAW, Agilent .d, Bruker .d, Sciex .wiff, and so on) is only possible using the vendors' own licensed libraries, which depend on .NET and are only available on Windows. This makes creating cross-platform software for reading those files effectively impossible. 

The most popular solution for open-source applications has been to use MSConvert, a part of the [ProteoWizard](https://proteowizard.sourceforge.io/) package, which bundles readers from most manufacturers and is able to convert the file formats from proprietary to mzML, mzXML, txt, etc. 

This short tutorial shows how to convert proprietary formats into mzML that can be then uploaded into LC-Inspector. 


# ↔ Converting using MSConvert (ProteoWizard)

You can download ProteoWizard's executable (of which MSConvert is a part) [here](https://proteowizard.sourceforge.io/download.html). There are binaries available for Windows and a Dockerized version for Linux. 

On Windows you need the [.NET Framework 4.7.2](https://dotnet.microsoft.com/download/thank-you/net472) (or newer), for newer Windows versions it should be already installed.


The usage is straightforward:

1. Launch MSConvert

<p align="center">
<img src="https://github.com/user-attachments/assets/59a82c53-fe00-42ef-951c-d19b5194fc8e" width="800" height"525" />
</p>

2. Browse to the files that you want to convert, select them, click `Add`.

3. Choose the `Output directory` (defaults to the same directory as input). 

4. Choose your Output format: `mzML` and in the `Extension` field type: .mzml

* (optional) if you know the exact content of the files you're converting and want to include SIM (single ion monitoring, MS1) and/or SRM (single reaction monitoring, MS2) scans, select those options now, apply peak picking filters, sum scans, etc. -- none of this is necessary for LC-Inspector, though

5. Click Start to start the conversion

6. ✨ You can now use the converted mzML files as input to LC-Inspector and other open-source mass spectrometry tools!

<p align="center">
<img src="https://github.com/user-attachments/assets/6557643e-6ecd-4b94-a936-c50912de6505" />
</p>

# 

In the future, support for other open file formats (.txt, .hdf5, mzXML, etc.) is also planned.

Also check out this tutorial from FragPipe for a DIA proteomics pipeline: https://fragpipe.nesvilab.org/docs/tutorial_convert.html