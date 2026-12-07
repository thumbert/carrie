
Since version 2.0.0, ICU extension is bundled up.  ggsql is not available for 2.0.1 yet.

```bash
cd ~/Downloads
curl -O http://extensions.duckdb.org/v2.0.1/windows_amd64/azure.duckdb_extension.gz
curl -O http://extensions.duckdb.org/v2.0.1/windows_amd64/httpfs.duckdb_extension.gz
curl -O http://extensions.duckdb.org/v2.0.1/windows_amd64/icu.duckdb_extension.gz
curl -O https://community-extensions.duckdb.org/v2.0.1/windows_amd64/webbed.duckdb_extension.gz
curl -O https://community-extensions.duckdb.org/v2.0.1/windows_amd64/zipfs.duckdb_extension.gz

packages=(azure httpfs webbed zipfs)
packages=(icu)

for package in "${packages[@]}"; do
  cp "$HOME/Downloads/${package}.duckdb_extension.gz" "$HOME/Documents/repos/git/thumbert/carrie/assets/"
done
```

Unzip the extension source files 
```bash
cd carrie/assets
cp -R ./* C:/Temp
gunzip httpfs.duckdb_extension.gz
```

Some of the community extensions are not signed. Open DuckDB in unsigned mode to install them. 
```bash
duckdb -unsigned
INSTALL 'C:\Temp\httpfs.duckdb_extension';
INSTALL 'C:\Temp\zipfs.duckdb_extension';
.exit
```


