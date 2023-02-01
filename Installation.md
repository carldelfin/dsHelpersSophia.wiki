Using [devtools](https://devtools.r-lib.org/): `devtools::install_github("carldelfin/dsHelpersSophia")`

Using [remotes](https://remotes.r-lib.org/): `remotes::install_github("carldelfin/dsHelpersSophia")`

For Windows users, that should be enough. For Linux users, some system packages are required. On a Debian-based system, install these using:

```bash
sudo apt install -y cmake libxml2-dev libcurl4-openssl-dev libssl-dev libfontconfig1-dev libharfbuzz-dev libfribidi-dev libfreetype6-dev libpng-dev libtiff5-dev libjpeg-dev
```

Adapt accordingly for non-Debian Linux flavours.

Several additional R packages are installed via dependencies. The following are the most important:

* [DSI](https://datashield.github.io/DSI/)
* [dsBaseClient](https://github.com/datashield/dsBaseClient)
* [dsSwissKnifeClient](https://github.com/sib-swiss/dsSwissKnifeClient)
* [dsQueryLibrary](https://github.com/sib-swiss/dsQueryLibrary)