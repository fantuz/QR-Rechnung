# QR-Rechnung

<!-- project-badges:start -->
<p align="center">
  <a href="postfinance_qrbill.py"><img src="https://img.shields.io/badge/Python-3.9%2B-3776ab?logo=python&amp;logoColor=white" alt="Python 3.9 or newer" height="20"></a>
  <a href="#offline-verification"><img src="https://img.shields.io/badge/tests-offline-507269" alt="Run the offline tests" height="20"></a>
  <a href="https://github.com/fantuz/QR-Rechnung/commits/main"><img src="https://img.shields.io/github/last-commit/fantuz/QR-Rechnung/main" alt="Last commit on main" height="20"></a>
  <br>
  <a href="#example"><img src="https://img.shields.io/badge/Swiss%20QR--bill-PDF-c42b39" alt="Swiss QR-bill PDF example" height="20"></a>
  <a href="qrbill_input.py"><img src="https://img.shields.io/badge/currency-CHF%20%7C%20EUR-365aa2" alt="CHF and EUR input validation" height="20"></a>
  <a href="#text-and-output"><img src="https://img.shields.io/badge/FileMaker-CSV%20%7C%20HTML-72509a" alt="CSV and HTML checksum files for FileMaker" height="20"></a>
</p>
<!-- project-badges:end -->

Create a Swiss QR-bill PDF from the command line with the [PostFinance QR generator](https://www.postfinance.ch/en/business/products/invoices/qr-bill/qr-generator.html#/). The client checks your inputs locally before sending invoice and address details to PostFinance.

<p align="center">
  <a href="https://github.com/fantuz/QR-Rechnung/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/Download-Source%20ZIP-16794b?style=for-the-badge&amp;logo=github" alt="Download the complete QR-Rechnung source ZIP from main" height="28"></a>
  <br>
  <a href="https://github.com/fantuz/QR-Rechnung/releases">GitHub Releases</a> · <a href="#example">Example</a> · <a href="#offline-verification">Offline verification</a>
</p>

Extract the ZIP and open a terminal in the extracted folder. Run `python3 postfinance_qrbill.py --help` with Python 3.9 or later. The client uses only the standard library. Keep `postfinance_qrbill.py` and `qrbill_input.py` together, along with `curl.sh` and `curl-rest.sh` for existing FileMaker integrations.

<p align="center">
  <a href="docs/screenshots/command-help.png"><img src="docs/screenshots/command-help.png" width="48%" alt="Command help showing QR reference, message and PDF output options"></a>
  <a href="docs/screenshots/offline-tests.png"><img src="docs/screenshots/offline-tests.png" width="48%" alt="Terminal showing a successful run of 25 offline tests"></a>
  <br>
  <em>Command help and a test run using simulated PostFinance responses.</em>
</p>

## Example

The IBAN and reference below are examples from SIX. Use the following command with your own validated payment details when generating a bill.

```sh
python3 postfinance_qrbill.py \
  -I 'CH4431999123000889012' \
  -b "Épreuves d’été & Fils" -a 'Rue de l’École' -n 12 \
  -p 1201 -t Genève -C CH -c CHF \
  -M '50,00' -R '00000820779122585742128669' \
  -G 'Brochures + épreuves, édition 2' \
  -d './PDF output' -f 'Facture été.pdf'
```

Create the output directory before running the command.

- Omit `-M` for an open amount. The legacy value `0` also leaves the amount open.
- Omit the debtor options to leave the recipient blank. A named debtor requires a name, postal code, and town. Use `--creditor-po-box` or `--debtor-po-box` for a P.O. box and omit the corresponding street and house number.
- A CHF QR-IBAN requires a QR reference. Pass 26 digits to calculate its check digit, or pass all 27 digits to validate it. With a standard IBAN use `-G` for the payment message. The PostFinance form exposes its reference field for QR-IBANs.
- The original short options and numeric codes such as `756` and `978` still work. The client also recognizes common country abbreviations and the original `curl.sh` country/currency ordering when it can distinguish the values. See `countries.dat` for other country codes.

## Text and output

Text is normalized to UTF-8 NFC. Supported accents, ligatures, apostrophes, ampersands, and plus signs are preserved. Curly quotes, typographic dashes, and spacing outside the SIX repertoire are converted to their supported equivalents. For other unsupported characters the command reports which field needs attention. See [SIX QR-bill guidelines, §4.1.1](https://www.six-group.com/dam/download/banking-services/standardization/qr-bill/ig-qr-bill-v2.4-en.pdf#page=30).

Each invocation uses its own PostFinance session. On success it saves the PDF and the existing `crc_ref.csv`, `crc_ref.html`, `crc_amt.csv`, and `crc_amt.html` checksum files for FileMaker. Check the exit status before reading them. Use separate output directories for overlapping runs because the checksum filenames are shared within each directory.

## Offline verification

```sh
python3 -B -m unittest -v
```

The tests use synthetic data and mock the PostFinance requests.
