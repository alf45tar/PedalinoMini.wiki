1. Download bootstrap files from https://github.com/twbs/bootstrap/releases/download/v4.1.3/bootstrap-4.1.3-dist.zip
2. Unzip file and select CSS file according to your needs (https://getbootstrap.com/docs/4.1/getting-started/contents/#css-files)
3. Edit CSS file and delete the <NUL> char at the ending
4. GZIP using 7-Zip or similar software
5. Save into 'data' directory
6. Calculate Subresource Integrity (https://www.w3.org/TR/SRI/)
7. Add `<link rel='stylesheet' href='/css/bootstrap.min.css' integrity='sha256-`_calculated subresource integrity hash_`' crossorigin='anonymous'>` into `<head>` section

The same process _mutatis mutandis_ works for jQquery (https://jquery.com/download/) and Popper (https://unpkg.com/popper.js/dist/umd/popper.min.js)