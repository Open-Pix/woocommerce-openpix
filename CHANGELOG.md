#### 3.0.2 (2026-12-22)

##### New Features

*  **i18n:**  add Spanish and use English source text (#1456) (42889d03)

##### Bug Fixes

*  **i18n:**  make the plugin translatable on WordPress.org and complete pt_BR (#1455) (b1331f08)

#### 3.0.1 (2026-12-22)

##### Chores

*  mark as tested with WordPress 7.2 and WooCommerce 11.4 (#1451) (fc929015)
*  remove bundled libphonenumber from the plugin (#1452) (2aa879ba)

##### Bug Fixes

*  drop leading zero from boleto phone numbers (#1453) (3bc09861)

#### 3.0.0 (2026-12-22)

##### Bug Fixes

*  use woovi.com domains for the production API, plugin and platform URLs (#1448) (9c679c6d)
* **svn-release:**  increase maxBuffer to handle large SVN checkout output (3c33890f)

#### 2.13.8 (2026-04-08)

##### Build System / Dependencies

* **change-log:**
  *  v2.13.6 (#1446) (12f5b686)
  *  v2.13.7 (#1442) (f2b44627)

##### New Features

*  add release skill (#1443) (37df65ce)

##### Bug Fixes

*  sync package.json version to 2.13.7 (c11f713b)
*  resolve plugin conflict with Pagar.me in WooCommerce checkout (#1444) (7c9291b4)

#### 2.13.6 (2026-04-08)

##### Build System / Dependencies

* **change-log:**  v2.13.7 (#1442) (f2b44627)

##### New Features

*  add release skill (#1443) (37df65ce)

##### Bug Fixes

*  resolve plugin conflict with Pagar.me in WooCommerce checkout (#1444) (7c9291b4)

#### 2.13.7 (2026-02-18)

##### Build System / Dependencies

* **change-log:**  v2.13.6 (#1438) (4d3793aa)

##### New Features

*  set Pix as default payment method in checkout (#1440) (e2ccc9e4)

##### Bug Fixes

*  add boleto-block.js and remove obsolete prod class from pack.sh (#1441) (2652e451)
*  update pack.sh and svn-release.ts to match renamed plugin file (#1439) (89bd2f32)

#### 2.13.6 (2026-02-11)

##### Build System / Dependencies

* **change-log:**  v2.13.4 (#1435) (bfb1f696)

##### New Features

*  rename plugin to openpix-for-woocommerce and add security improvements (#1436) (adab3071)

##### Bug Fixes

*  more fix (#1437) (5daeadd2)

#### 2.13.6 (2026-02-11)

##### Build System / Dependencies

* **change-log:**  v2.13.4 (#1435) (bfb1f696)

##### New Features

*  rename plugin to openpix-for-woocommerce and add security improvements (#1436) (adab3071)

##### Bug Fixes

*  more fix (#1437) (5daeadd2)

#### 2.13.4 (2026-01-27)

##### Build System / Dependencies

* **change-log:**  v2.13.3 (#1427) (180d5569)

##### New Features

*  tag release workflow (#1433) (e34b951e)
* **boleto:**  add new payment support boleto (#1431) (7deb3634)

##### Bug Fixes

*  add contributors own of plugin (#1434) (ea7c8952)
*  improve changelog script to update readme.txt (#1432) (8f9fd9a7)
*  publish tag (#1430) (91de68b5)
*  update changelog yml (#1429) (cad40aed)
*  imrpove svn release and changelog script (#1428) (db34ee8e)

#### 2.13.3 (2025-11-19)

##### Build System / Dependencies

* **change-log:**
  *  v2.13.2 (#1422) (a41c49bf)
  *  v2.13.1 (#1420) (263b4b59)
  *  v2.13.0 (#1419) (aacbdf73)
  *  v2.12.2 (#1416) (6ddd7101)
  *  v2.12.1 (#1414) (b1a94f6a)
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

*  add support sandbox (#1418) (2c75ceba)
*  add svn script release (#1417) (f84a7307)
* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  back version to sync prod (#1426) (59c0a01a)
*  remove phone validation blocking valid numbers and clean up translations (#1423) (8fc087ec)
*  improve config strategy and use plugin_dir_path (#1421) (72704452)
*  remove invalid phone number in customer create api (#1415) (fe8de940)
*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.13.4 (2025-11-19)

##### Bug Fixes

*  remove billing_cellphone validation that was blocking checkout for valid phone numbers

#### 2.13.3 (2025-11-13)

##### Bug Fixes

*  remove billing_phone validation that was blocking checkout for valid phone numbers

#### 2.13.2 (2025-06-30)

##### Build System / Dependencies

* **change-log:**
  *  v2.13.1 (#1420) (263b4b59)
  *  v2.13.0 (#1419) (aacbdf73)
  *  v2.12.2 (#1416) (6ddd7101)
  *  v2.12.1 (#1414) (b1a94f6a)
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

*  add support sandbox (#1418) (2c75ceba)
*  add svn script release (#1417) (f84a7307)
* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  improve config strategy and use plugin_dir_path (#1421) (72704452)
*  remove invalid phone number in customer create api (#1415) (fe8de940)
*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.13.1 (2025-05-07)

##### Build System / Dependencies

* **change-log:**
  *  v2.13.0 (#1419) (aacbdf73)
  *  v2.12.2 (#1416) (6ddd7101)
  *  v2.12.1 (#1414) (b1a94f6a)
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

*  add support sandbox (#1418) (2c75ceba)
*  add svn script release (#1417) (f84a7307)
* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  remove invalid phone number in customer create api (#1415) (fe8de940)
*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.13.0 (2025-05-07)

##### Build System / Dependencies

* **change-log:**
  *  v2.12.2 (#1416) (6ddd7101)
  *  v2.12.1 (#1414) (b1a94f6a)
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

*  add support sandbox (#1418) (2c75ceba)
*  add svn script release (#1417) (f84a7307)
* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  remove invalid phone number in customer create api (#1415) (fe8de940)
*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.12.2 (2025-04-17)

##### Build System / Dependencies

* **change-log:**
  *  v2.12.1 (#1414) (b1a94f6a)
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  remove invalid phone number in customer create api (#1415) (fe8de940)
*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.12.1 (2025-03-05)

##### Build System / Dependencies

* **change-log:**
  *  v2.12.0 (#1409) (02be24e6)
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

*  remove named arguments php8 (#1413) (5dbf61ce)
* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.12.0 (2025-02-19)

##### Build System / Dependencies

* **change-log:**
  *  v2.11.0 (#1404) (920b012e)
  *  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

* **update:**
  *  update tested up to (#1405) (9b453d69)
  *  update the readme.txt (e5517bdd)
* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.11.0 (2024-11-13)

##### Build System / Dependencies

* **change-log:**  v2.10.10 (#1400) (3a2c5a8b)

##### New Features

* **correlationID:**  save correlationID before of all (#1403) (4bf599a9)
* **timeout:**
  *  update timeout of request (#1402) (658cd1d4)
  *  update timeout of request (f37f7bf7)
* **release:**  v2.10.9 (#1398) (979c0cd3)
* **update:**  update the readme.txt (e5517bdd)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

##### Other Changes

* //github.com/Open-Pix/woocommerce-openpix (1d8dd637)

#### 2.10.10 (2024-03-15)

##### New Features

* **release:**  v2.10.9 (#1398) (979c0cd3)
* **update:**  update the readme.txt (e5517bdd)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

* **pack:**  add checkout blocks to pack script (#1399) (a536a55d)
* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

#### 2.10.9 (2024-02-22)

##### New Features

* **update:**  update the readme.txt (e5517bdd)
* **pix:**  add email hook (#1397) (2febc373)

##### Bug Fixes

* **checkout:**
  *  show gateway description (#1396) (acbe5ee8)
  *  add checkout blocks compatibility for pix (#1395) (9ad16297)
* **features:**  declare compability with checkout blocks (#1394) (5e9710be)

#### 2.10.8 (2023-12-21)

##### Build System / Dependencies

* **change-log:**
  *  v2.10.7 (#1389) (53bd30c0)
  *  v2.10.6 (#1383) (5b51db52)
  *  v2.10.5 (#1350) (f3f8ccef)
  *  v2.10.4 (#1347) (f7d8225e)
  *  v2.10.3 (#1343) (b30c141a)
  *  v2.10.2 (#1338) (dce42a35)
  *  v2.10.1 (#1332) (8f41105f)
  *  v2.10.0 (#1295) (bbd3ac8a)
  *  v2.9.1 (#1273) (572c835f)
  *  v2.9.0 (#1258) (5bf19067)
  *  v2.8.1 (#1219) (6abb33a0)
* **deps-dev:**
  *  bump eslint-config-prettier from 8.10.0 to 9.0.0 (#1145) (95403e7e)
  *  bump @testing-library/jest-dom and @types/testing-library__jest-dom (#1267) (65f344b3)
  *  bump lint-staged from 13.2.3 to 15.0.2 (#1297) (ed14c7b7)
  *  bump eslint and @types/eslint (#1344) (6eb61aa0)
  *  bump @babel/preset-env and @types/babel__preset-env (#1378) (6d4d1b80)
  *  bump @babel/plugin-transform-runtime (#1379) (eb6b0b8f)
  *  bump @babel/preset-typescript from 7.23.2 to 7.23.3 (#1377) (e2325098)
  *  bump @babel/plugin-proposal-export-default-from (#1380) (7c9d89a5)
  *  bump @babel/plugin-transform-typescript (#1376) (5e17def3)
  *  bump @types/dotenv-safe from 8.1.4 to 8.1.5 (#1369) (890a3816)
  *  bump @types/react-dom from 18.2.14 to 18.2.15 (#1371) (e805795c)
  *  bump @types/qrcode.react from 1.0.4 to 1.0.5 (#1366) (6120fbb8)
  *  bump @types/rebass from 4.0.12 to 4.0.13 (#1370) (6c8aac75)
  *  bump @types/dotenv-webpack from 7.0.6 to 7.0.7 (#1368) (5b9a9db4)
  *  bump @types/jquery from 3.5.26 to 3.5.27 (#1367) (b4feda73)
  *  bump @types/unused-files-webpack-plugin (#1365) (9c3fdb6e)
  *  bump @types/react from 18.2.36 to 18.2.37 (#1364) (4fa5f852)
  *  bump @types/hard-source-webpack-plugin (#1363) (7ead250c)
  *  bump @types/koa-static from 4.0.3 to 4.0.4 (#1357) (f93e7aaf)
  *  bump @types/webpack-plugin-serve from 1.4.4 to 1.4.5 (#1360) (f5c82e5c)
  *  bump @types/styled-components from 5.1.29 to 5.1.30 (#1361) (333bcd67)
  *  bump @types/isomorphic-fetch from 0.0.38 to 0.0.39 (#1362) (13c13504)
  *  bump @types/styled-system from 5.1.21 to 5.1.22 (#1359) (b853adfb)
  *  bump @types/uuid from 9.0.6 to 9.0.7 (#1358) (e7fbdd5f)
  *  bump @types/koa from 2.13.10 to 2.13.11 (#1356) (4e09600e)
  *  bump @types/core-js from 2.5.7 to 2.5.8 (#1355) (905045ef)
  *  bump @types/jquery from 3.5.25 to 3.5.26 (#1354) (e2d4c69a)
  *  bump @types/styled-system from 5.1.20 to 5.1.21 (#1353) (4494df4d)
  *  bump @types/babel__core from 7.20.3 to 7.20.4 (#1352) (9e700a3a)
  *  bump @types/react from 18.2.35 to 18.2.36 (#1351) (852f04e3)
  *  bump @types/react from 18.2.34 to 18.2.35 (#1345) (34926756)
  *  bump eslint-plugin-jsx-a11y from 6.7.1 to 6.8.0 (#1340) (d1c23079)
  *  bump @types/react from 18.2.33 to 18.2.34 (#1339) (c6cc32d4)
  *  bump @types/react from 18.2.32 to 18.2.33 (#1333) (af4e2143)
  *  bump eslint-plugin-import from 2.28.1 to 2.29.0 (#1303) (04eb5af6)
  *  bump @types/react from 18.2.31 to 18.2.32 (#1330) (6d8f6cc8)
  *  bump eslint-import-resolver-webpack (#1302) (2ac0e514)
  *  bump @types/jquery from 3.5.24 to 3.5.25 (#1301) (970afb7e)
  *  bump @types/react from 18.2.30 to 18.2.31 (#1300) (fac10386)
  *  bump @types/react from 18.2.28 to 18.2.30 (#1298) (0c520afc)
  *  bump @types/unused-files-webpack-plugin (#1296) (f6e19ac4)
  *  bump @types/jquery from 3.5.22 to 3.5.24 (#1293) (f759e60c)
  *  bump @types/react-dom from 18.2.13 to 18.2.14 (#1294) (b0b23054)
  *  bump @types/koa from 2.13.9 to 2.13.10 (#1287) (1bddb454)
  *  bump @types/styled-components from 5.1.28 to 5.1.29 (#1291) (0ae91ef3)
  *  bump @types/uuid from 9.0.5 to 9.0.6 (#1292) (e25a24a4)
  *  bump @types/styled-system from 5.1.19 to 5.1.20 (#1290) (a3e00158)
  *  bump @types/qrcode.react from 1.0.3 to 1.0.4 (#1289) (ef7dc279)
  *  bump @types/webpack-plugin-serve from 1.4.3 to 1.4.4 (#1288) (8a1a8704)
  *  bump @types/isomorphic-fetch from 0.0.37 to 0.0.38 (#1285) (ef18ce8c)
  *  bump @types/rebass from 4.0.11 to 4.0.12 (#1286) (7b9fd957)
  *  bump @types/koa-static from 4.0.2 to 4.0.3 (#1284) (a6e4c0d2)
  *  bump @types/hard-source-webpack-plugin (#1283) (600fa163)
  *  bump @types/dotenv-safe from 8.1.3 to 8.1.4 (#1278) (d83c96fd)
  *  bump @types/dotenv-webpack from 7.0.4 to 7.0.6 (#1277) (5ed54ea2)
  *  bump @types/core-js from 2.5.6 to 2.5.7 (#1276) (42a4581a)
  *  bump @types/babel__core from 7.20.2 to 7.20.3 (#1275) (0d8a2b32)
  *  bump esbuild from 0.19.4 to 0.19.5 (#1274) (34a74d81)
  *  bump webpack-merge from 5.9.0 to 5.10.0 (#1272) (37797c0b)
  *  bump webpack from 5.88.2 to 5.89.0 (#1269) (19bb98c2)
  *  bump @babel/preset-typescript from 7.23.0 to 7.23.2 (#1266) (9ec28371)
  *  bump @babel/plugin-transform-runtime (#1264) (fd8d7d73)
  *  bump @types/react-dom from 18.2.12 to 18.2.13 (#1262) (9c300700)
  *  bump @types/styled-system from 5.1.18 to 5.1.19 (#1263) (dffe7a9e)
  *  bump @types/react from 18.2.25 to 18.2.28 (#1261) (f519237d)
  *  bump @types/react-dom from 18.2.11 to 18.2.12 (#1259) (4517a9f6)
  *  bump @types/react-dom from 18.2.10 to 18.2.11 (#1256) (509c72cf)
  *  bump @types/jquery from 3.5.21 to 3.5.22 (#1255) (ee988695)
  *  bump @types/uuid from 9.0.4 to 9.0.5 (#1254) (575b8260)
  *  bump @types/react from 18.2.24 to 18.2.25 (#1250) (71eb7af9)
  *  bump @types/jquery from 3.5.20 to 3.5.21 (#1251) (9207d866)
  *  bump @types/react-dom from 18.2.8 to 18.2.10 (#1249) (6d2d61ee)
  *  bump @types/react from 18.2.23 to 18.2.24 (#1248) (92f57d89)
  *  bump @types/react-dom from 18.2.7 to 18.2.8 (#1246) (66c3fa5c)
  *  bump esbuild from 0.19.3 to 0.19.4 (#1247) (9767e8b4)
  *  bump @types/rebass from 4.0.10 to 4.0.11 (#1245) (af1bcedb)
  *  bump @types/jquery from 3.5.19 to 3.5.20 (#1244) (bc75d5d5)
  *  bump @types/isomorphic-fetch from 0.0.36 to 0.0.37 (#1243) (5dd9573f)
  *  bump @types/react from 18.2.22 to 18.2.23 (#1242) (1bbac76c)
  *  bump @babel/preset-typescript from 7.22.15 to 7.23.0 (#1241) (16a7d490)
  *  bump @types/styled-components from 5.1.27 to 5.1.28 (#1240) (66fef4b3)
  *  bump @types/webpack-plugin-serve from 1.4.2 to 1.4.3 (#1239) (dd069d63)
  *  bump @octokit/rest from 20.0.1 to 20.0.2 (#1238) (6da084d5)
  *  bump @types/styled-system from 5.1.17 to 5.1.18 (#1237) (91969ba5)
  *  bump eslint-import-resolver-typescript (#1236) (fa6bf8e4)
  *  bump simple-git from 3.19.1 to 3.20.0 (#1234) (fe0bbdcf)
  *  bump @types/dotenv-safe from 8.1.2 to 8.1.3 (#1232) (b009d75a)
  *  bump eslint-plugin-cypress from 2.14.0 to 2.15.1 (#1231) (b2a25eec)
  *  bump @types/react from 18.2.21 to 18.2.22 (#1230) (67b82463)
  *  bump @types/babel__core from 7.20.1 to 7.20.2 (#1229) (18a85901)
  *  bump @testing-library/user-event from 14.5.0 to 14.5.1 (#1228) (d7b1d28b)
  *  bump @types/hard-source-webpack-plugin (#1227) (72c1a2c2)
  *  bump @testing-library/dom from 9.3.1 to 9.3.3 (#1225) (fe8a827d)
  *  bump @types/jquery from 3.5.18 to 3.5.19 (#1224) (6b72055a)
  *  bump esbuild-register from 3.4.2 to 3.5.0 (#1223) (2ec48863)
  *  bump @testing-library/user-event from 14.4.3 to 14.5.0 (#1222) (9d97d1c2)
  *  bump @types/koa from 2.13.8 to 2.13.9 (#1221) (c063ea60)
  *  bump @types/uuid from 9.0.3 to 9.0.4 (#1220) (d8b0a0e1)
  *  bump jest-environment-jsdom from 29.6.4 to 29.7.0 (#1217) (8d070876)
  *  bump babel-jest from 29.6.4 to 29.7.0 (#1216) (173ab521)
  *  bump esbuild from 0.19.2 to 0.19.3 (#1218) (2aff25c1)
  *  bump jest from 29.6.4 to 29.7.0 (#1215) (37f6c75a)
  *  bump @babel/plugin-proposal-export-default-from (#1212) (01454cd8)
  *  bump eslint from 8.48.0 to 8.49.0 (#1211) (8d9c4806)
  *  bump @types/styled-components from 5.1.26 to 5.1.27 (#1210) (dc852eae)
  *  bump @babel/preset-env from 7.22.14 to 7.22.15 (#1202) (26740620)
  *  bump @babel/preset-typescript from 7.22.11 to 7.22.15 (#1206) (8e314736)
  *  bump @babel/plugin-transform-runtime (#1203) (1737232d)
  *  bump @types/core-js from 2.5.5 to 2.5.6 (#1205) (ee3987ce)
  *  bump @babel/plugin-transform-typescript (#1204) (9880aa71)
  *  bump @babel/preset-react from 7.22.5 to 7.22.15 (#1201) (605d3beb)
  *  bump @types/jquery from 3.5.17 to 3.5.18 (#1200) (2bf70c32)
  *  bump @types/uuid from 9.0.2 to 9.0.3 (#1197) (f6a226bb)
  *  bump @types/qrcode.react from 1.0.2 to 1.0.3 (#1199) (6bdf7232)
  *  bump @babel/preset-env from 7.22.10 to 7.22.14 (#1198) (c96c4522)
  *  bump @types/unused-files-webpack-plugin (#1196) (1e30a131)

##### Chores

* **version:**
  *  bump woocommerce (#1388) (4f78df67)
  *  bump tested wordpress version (#1387) (acce36d7)
* **pack:**  add pix crediary gateway to packer script (#1280) (5fe11b74)

##### New Features

* **type:**  removing type notation of php (#1391) (263bcbb0)
* **clean:**  clean (#1390) (3b1f721d)
* **logs:**  tail logs (#1382) (83107b17)
* **bump:**  bupm (#1381) (46910ae0)
* **correlationID:**  remove checkout_scripts (#1374) (d565f327)
* **process-payment:**  generate correlationID from order information (#1373) (2930367f)
* **crediary:**  add better legacy order storage mode support (#1349) (2147c183)
* **parcelado:**  add better legacy order storage mode support (#1348) (c3869080)
* **pix:**  add order id redirect variable (#1342) (9390d9ae)
* **thankyou:**  log data (#1305) (2ce809db)
* **payment-gateway:**  add pix crediary (#1279) (54378e8a)
* **checkout:**
  *  add variables in redirect url (#1270) (4eb9e28c)
  *  redirect user to another page if option is provided (#1253) (5cb25a0e)
  *  send address when using normal pix (#1209) (abe76e89)
* **settings:**  add redirect url after charge is paid option (#1252) (b9456e4a)
*  add oneclick v2 button (#1207) (70150af4)

##### Bug Fixes

* **version:**  add php support on docs (#1392) (58df8e84)
* **get-meta:**  use only one param (#1375) (1dc6fb76)
* **pix-payment-method:**  add better support for legacy order storage mode (#1346) (634640ed)
* **parcelado:**
  *  idempotent inicialization (#1337) (85d747dd)
  *  remove unexpected brace (#1325) (3efd3be2)
  *  hpos (#1308) (406e9fed)
* **crediary:**
  *  idempotent inicialization (#1336) (283ba3ba)
  *  hpos (#1307) (f23b4e95)
* **pix:**
  *  idempotency (#1335) (c0733cf8)
  *  remove order id (#1326) (6382653b)
* **readme:**  changelog (#1334) (bdb14650)
* **webhook:**
  *  get correlationID correctly on woovi parcelado (#1331) (804c5495)
  *  add more compability with hpos on parcelado webhook (#1324) (b925382d)
  *  add more support for hpos on crediary webhook (#1323) (8d22eab8)
  *  use woo api for hpos compatibility on pix gateway (#1322) (25e39b68)
  *  bring back webhook signature validation (#1314) (de25b41d)
  *  support hpos on woovi parcelado (#1313) (1b465da6)
  *  hpos crediary (#1312) (77d51349)
  *  return order id on pix gateway's webhook for the sake of debugging (#1311) (ac95d4ed)
  *  get order using woo API on pix gateway (#1310) (f0a4b27d)
* **order-detail:**
  *  unique gateway on woovi parcelado (#1329) (c360c367)
  *  check if gateway if crediary (#1328) (7e031755)
  *  only show qrcode if gateway is the current on pix (#1327) (6220412a)
  *  show qrcode when myaccount postname is non english and support hpos on crediary (#1320) (3ad3d92a)
  *  display qrcode when postname is non-english and support hpos on parcelado (#1319) (416d7176)
* **woo:**  declare hpos compability (#1321) (7c9f4d9d)
* **qrcode:**  show qrcode on non-english account pages and support hpos (#1318) (ad28e035)
* **hpos:**  add support for hpos on checkout (#1306) (136a9608)
* **thank-you:**  remove unused fields (#1304) (071809fa)
* **settings:**
  *  improve crediary description (#1282) (19a78ba3)
  *  disable temporarily 1click (#1281) (7d9340f8)
* **checkout:**
  *  fixed parameters on redirect url (#1271) (f65c75aa)
  *  make complement optional on normal pix (#1214) (285ec6e8)

##### Refactors

* **crediary:**  remove giftback and dead code (#1386) (2cfed333)
* **parcelado:**
  *  remove dead code and giftback (#1385) (6c082ab1)
  *  drop unused global (#1317) (c417efac)
* **pix:**
  *  remove dead code with giftback (#1384) (80c52637)
  *  avoid unused globals (#1316) (eb61d988)
* **webhook:**
  *  drop duplicated order existing check (#1315) (8589949e)
  *  drop unused class (#1309) (3aad5287)

#### 2.10.7 (2023-11-13)

##### Build System / Dependencies

* **change-log:**  v2.10.6 (#1383) (5b51db52)

##### Chores

* **version:**
  *  bump woocommerce (#1388) (4f78df67)
  *  bump tested wordpress version (#1387) (acce36d7)

##### Refactors

* **crediary:**  remove giftback and dead code (#1386) (2cfed333)
* **parcelado:**  remove dead code and giftback (#1385) (6c082ab1)
* **pix:**  remove dead code with giftback (#1384) (80c52637)

#### 2.10.6 (2023-11-10)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint-config-prettier from 8.10.0 to 9.0.0 (#1145) (95403e7e)
  *  bump @testing-library/jest-dom and @types/testing-library__jest-dom (#1267) (65f344b3)
  *  bump lint-staged from 13.2.3 to 15.0.2 (#1297) (ed14c7b7)
  *  bump eslint and @types/eslint (#1344) (6eb61aa0)
  *  bump @babel/preset-env and @types/babel__preset-env (#1378) (6d4d1b80)
  *  bump @babel/plugin-transform-runtime (#1379) (eb6b0b8f)
  *  bump @babel/preset-typescript from 7.23.2 to 7.23.3 (#1377) (e2325098)
  *  bump @babel/plugin-proposal-export-default-from (#1380) (7c9d89a5)
  *  bump @babel/plugin-transform-typescript (#1376) (5e17def3)
  *  bump @types/dotenv-safe from 8.1.4 to 8.1.5 (#1369) (890a3816)
  *  bump @types/react-dom from 18.2.14 to 18.2.15 (#1371) (e805795c)
  *  bump @types/qrcode.react from 1.0.4 to 1.0.5 (#1366) (6120fbb8)
  *  bump @types/rebass from 4.0.12 to 4.0.13 (#1370) (6c8aac75)
  *  bump @types/dotenv-webpack from 7.0.6 to 7.0.7 (#1368) (5b9a9db4)
  *  bump @types/jquery from 3.5.26 to 3.5.27 (#1367) (b4feda73)
  *  bump @types/unused-files-webpack-plugin (#1365) (9c3fdb6e)
  *  bump @types/react from 18.2.36 to 18.2.37 (#1364) (4fa5f852)
  *  bump @types/hard-source-webpack-plugin (#1363) (7ead250c)
  *  bump @types/koa-static from 4.0.3 to 4.0.4 (#1357) (f93e7aaf)
  *  bump @types/webpack-plugin-serve from 1.4.4 to 1.4.5 (#1360) (f5c82e5c)
  *  bump @types/styled-components from 5.1.29 to 5.1.30 (#1361) (333bcd67)
  *  bump @types/isomorphic-fetch from 0.0.38 to 0.0.39 (#1362) (13c13504)
  *  bump @types/styled-system from 5.1.21 to 5.1.22 (#1359) (b853adfb)
  *  bump @types/uuid from 9.0.6 to 9.0.7 (#1358) (e7fbdd5f)
  *  bump @types/koa from 2.13.10 to 2.13.11 (#1356) (4e09600e)
  *  bump @types/core-js from 2.5.7 to 2.5.8 (#1355) (905045ef)
  *  bump @types/jquery from 3.5.25 to 3.5.26 (#1354) (e2d4c69a)
  *  bump @types/styled-system from 5.1.20 to 5.1.21 (#1353) (4494df4d)
  *  bump @types/babel__core from 7.20.3 to 7.20.4 (#1352) (9e700a3a)
  *  bump @types/react from 18.2.35 to 18.2.36 (#1351) (852f04e3)
  *  bump @types/react from 18.2.34 to 18.2.35 (#1345) (34926756)
* **change-log:**
  *  v2.10.5 (#1350) (f3f8ccef)
  *  v2.10.4 (#1347) (f7d8225e)
  *  v2.10.3 (#1343) (b30c141a)

##### New Features

* **logs:**  tail logs (#1382) (83107b17)
* **bump:**  bupm (#1381) (46910ae0)
* **correlationID:**  remove checkout_scripts (#1374) (d565f327)
* **process-payment:**  generate correlationID from order information (#1373) (2930367f)
* **crediary:**  add better legacy order storage mode support (#1349) (2147c183)
* **parcelado:**  add better legacy order storage mode support (#1348) (c3869080)

##### Bug Fixes

* **get-meta:**  use only one param (#1375) (1dc6fb76)
* **pix-payment-method:**  add better support for legacy order storage mode (#1346) (634640ed)

#### 2.10.5 (2023-11-06)

##### Build System / Dependencies

* **change-log:**  v2.10.4 (#1347) (f7d8225e)

##### New Features

* **crediary:**  add better legacy order storage mode support (#1349) (2147c183)
* **parcelado:**  add better legacy order storage mode support (#1348) (c3869080)

#### 2.10.4 (2023-11-06)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @types/react from 18.2.34 to 18.2.35 (#1345) (34926756)
  *  bump eslint-plugin-jsx-a11y from 6.7.1 to 6.8.0 (#1340) (d1c23079)
  *  bump @types/react from 18.2.33 to 18.2.34 (#1339) (c6cc32d4)
  *  bump @types/react from 18.2.32 to 18.2.33 (#1333) (af4e2143)
  *  bump eslint-plugin-import from 2.28.1 to 2.29.0 (#1303) (04eb5af6)
  *  bump @types/react from 18.2.31 to 18.2.32 (#1330) (6d8f6cc8)
  *  bump eslint-import-resolver-webpack (#1302) (2ac0e514)
  *  bump @types/jquery from 3.5.24 to 3.5.25 (#1301) (970afb7e)
  *  bump @types/react from 18.2.30 to 18.2.31 (#1300) (fac10386)
  *  bump @types/react from 18.2.28 to 18.2.30 (#1298) (0c520afc)
  *  bump @types/unused-files-webpack-plugin (#1296) (f6e19ac4)
  *  bump @types/jquery from 3.5.22 to 3.5.24 (#1293) (f759e60c)
  *  bump @types/react-dom from 18.2.13 to 18.2.14 (#1294) (b0b23054)
  *  bump @types/koa from 2.13.9 to 2.13.10 (#1287) (1bddb454)
  *  bump @types/styled-components from 5.1.28 to 5.1.29 (#1291) (0ae91ef3)
  *  bump @types/uuid from 9.0.5 to 9.0.6 (#1292) (e25a24a4)
  *  bump @types/styled-system from 5.1.19 to 5.1.20 (#1290) (a3e00158)
  *  bump @types/qrcode.react from 1.0.3 to 1.0.4 (#1289) (ef7dc279)
  *  bump @types/webpack-plugin-serve from 1.4.3 to 1.4.4 (#1288) (8a1a8704)
  *  bump @types/isomorphic-fetch from 0.0.37 to 0.0.38 (#1285) (ef18ce8c)
  *  bump @types/rebass from 4.0.11 to 4.0.12 (#1286) (7b9fd957)
  *  bump @types/koa-static from 4.0.2 to 4.0.3 (#1284) (a6e4c0d2)
  *  bump @types/hard-source-webpack-plugin (#1283) (600fa163)
  *  bump @types/dotenv-safe from 8.1.3 to 8.1.4 (#1278) (d83c96fd)
  *  bump @types/dotenv-webpack from 7.0.4 to 7.0.6 (#1277) (5ed54ea2)
  *  bump @types/core-js from 2.5.6 to 2.5.7 (#1276) (42a4581a)
  *  bump @types/babel__core from 7.20.2 to 7.20.3 (#1275) (0d8a2b32)
  *  bump esbuild from 0.19.4 to 0.19.5 (#1274) (34a74d81)
  *  bump webpack-merge from 5.9.0 to 5.10.0 (#1272) (37797c0b)
  *  bump webpack from 5.88.2 to 5.89.0 (#1269) (19bb98c2)
  *  bump @babel/preset-typescript from 7.23.0 to 7.23.2 (#1266) (9ec28371)
  *  bump @babel/plugin-transform-runtime (#1264) (fd8d7d73)
  *  bump @types/react-dom from 18.2.12 to 18.2.13 (#1262) (9c300700)
  *  bump @types/styled-system from 5.1.18 to 5.1.19 (#1263) (dffe7a9e)
  *  bump @types/react from 18.2.25 to 18.2.28 (#1261) (f519237d)
  *  bump @types/react-dom from 18.2.11 to 18.2.12 (#1259) (4517a9f6)
  *  bump @types/react-dom from 18.2.10 to 18.2.11 (#1256) (509c72cf)
  *  bump @types/jquery from 3.5.21 to 3.5.22 (#1255) (ee988695)
  *  bump @types/uuid from 9.0.4 to 9.0.5 (#1254) (575b8260)
  *  bump @types/react from 18.2.24 to 18.2.25 (#1250) (71eb7af9)
  *  bump @types/jquery from 3.5.20 to 3.5.21 (#1251) (9207d866)
  *  bump @types/react-dom from 18.2.8 to 18.2.10 (#1249) (6d2d61ee)
  *  bump @types/react from 18.2.23 to 18.2.24 (#1248) (92f57d89)
  *  bump @types/react-dom from 18.2.7 to 18.2.8 (#1246) (66c3fa5c)
  *  bump esbuild from 0.19.3 to 0.19.4 (#1247) (9767e8b4)
  *  bump @types/rebass from 4.0.10 to 4.0.11 (#1245) (af1bcedb)
  *  bump @types/jquery from 3.5.19 to 3.5.20 (#1244) (bc75d5d5)
  *  bump @types/isomorphic-fetch from 0.0.36 to 0.0.37 (#1243) (5dd9573f)
  *  bump @types/react from 18.2.22 to 18.2.23 (#1242) (1bbac76c)
  *  bump @babel/preset-typescript from 7.22.15 to 7.23.0 (#1241) (16a7d490)
  *  bump @types/styled-components from 5.1.27 to 5.1.28 (#1240) (66fef4b3)
  *  bump @types/webpack-plugin-serve from 1.4.2 to 1.4.3 (#1239) (dd069d63)
  *  bump @octokit/rest from 20.0.1 to 20.0.2 (#1238) (6da084d5)
  *  bump @types/styled-system from 5.1.17 to 5.1.18 (#1237) (91969ba5)
  *  bump eslint-import-resolver-typescript (#1236) (fa6bf8e4)
  *  bump simple-git from 3.19.1 to 3.20.0 (#1234) (fe0bbdcf)
  *  bump @types/dotenv-safe from 8.1.2 to 8.1.3 (#1232) (b009d75a)
  *  bump eslint-plugin-cypress from 2.14.0 to 2.15.1 (#1231) (b2a25eec)
  *  bump @types/react from 18.2.21 to 18.2.22 (#1230) (67b82463)
  *  bump @types/babel__core from 7.20.1 to 7.20.2 (#1229) (18a85901)
  *  bump @testing-library/user-event from 14.5.0 to 14.5.1 (#1228) (d7b1d28b)
  *  bump @types/hard-source-webpack-plugin (#1227) (72c1a2c2)
  *  bump @testing-library/dom from 9.3.1 to 9.3.3 (#1225) (fe8a827d)
  *  bump @types/jquery from 3.5.18 to 3.5.19 (#1224) (6b72055a)
  *  bump esbuild-register from 3.4.2 to 3.5.0 (#1223) (2ec48863)
  *  bump @testing-library/user-event from 14.4.3 to 14.5.0 (#1222) (9d97d1c2)
  *  bump @types/koa from 2.13.8 to 2.13.9 (#1221) (c063ea60)
  *  bump @types/uuid from 9.0.3 to 9.0.4 (#1220) (d8b0a0e1)
  *  bump jest-environment-jsdom from 29.6.4 to 29.7.0 (#1217) (8d070876)
  *  bump babel-jest from 29.6.4 to 29.7.0 (#1216) (173ab521)
  *  bump esbuild from 0.19.2 to 0.19.3 (#1218) (2aff25c1)
  *  bump jest from 29.6.4 to 29.7.0 (#1215) (37f6c75a)
  *  bump @babel/plugin-proposal-export-default-from (#1212) (01454cd8)
  *  bump eslint from 8.48.0 to 8.49.0 (#1211) (8d9c4806)
  *  bump @types/styled-components from 5.1.26 to 5.1.27 (#1210) (dc852eae)
  *  bump @babel/preset-env from 7.22.14 to 7.22.15 (#1202) (26740620)
  *  bump @babel/preset-typescript from 7.22.11 to 7.22.15 (#1206) (8e314736)
  *  bump @babel/plugin-transform-runtime (#1203) (1737232d)
  *  bump @types/core-js from 2.5.5 to 2.5.6 (#1205) (ee3987ce)
  *  bump @babel/plugin-transform-typescript (#1204) (9880aa71)
  *  bump @babel/preset-react from 7.22.5 to 7.22.15 (#1201) (605d3beb)
  *  bump @types/jquery from 3.5.17 to 3.5.18 (#1200) (2bf70c32)
  *  bump @types/uuid from 9.0.2 to 9.0.3 (#1197) (f6a226bb)
  *  bump @types/qrcode.react from 1.0.2 to 1.0.3 (#1199) (6bdf7232)
  *  bump @babel/preset-env from 7.22.10 to 7.22.14 (#1198) (c96c4522)
  *  bump @types/unused-files-webpack-plugin (#1196) (1e30a131)
* **change-log:**
  *  v2.10.3 (#1343) (b30c141a)
  *  v2.10.2 (#1338) (dce42a35)
  *  v2.10.1 (#1332) (8f41105f)
  *  v2.10.0 (#1295) (bbd3ac8a)
  *  v2.9.1 (#1273) (572c835f)
  *  v2.9.0 (#1258) (5bf19067)
  *  v2.8.1 (#1219) (6abb33a0)

##### Chores

* **pack:**  add pix crediary gateway to packer script (#1280) (5fe11b74)

##### New Features

* **pix:**  add order id redirect variable (#1342) (9390d9ae)
* **thankyou:**  log data (#1305) (2ce809db)
* **payment-gateway:**  add pix crediary (#1279) (54378e8a)
* **checkout:**
  *  add variables in redirect url (#1270) (4eb9e28c)
  *  redirect user to another page if option is provided (#1253) (5cb25a0e)
  *  send address when using normal pix (#1209) (abe76e89)
* **settings:**  add redirect url after charge is paid option (#1252) (b9456e4a)
*  add oneclick v2 button (#1207) (70150af4)

##### Bug Fixes

* **pix-payment-method:**  add better support for legacy order storage mode (#1346) (634640ed)
* **parcelado:**
  *  idempotent inicialization (#1337) (85d747dd)
  *  remove unexpected brace (#1325) (3efd3be2)
  *  hpos (#1308) (406e9fed)
* **crediary:**
  *  idempotent inicialization (#1336) (283ba3ba)
  *  hpos (#1307) (f23b4e95)
* **pix:**
  *  idempotency (#1335) (c0733cf8)
  *  remove order id (#1326) (6382653b)
* **readme:**  changelog (#1334) (bdb14650)
* **webhook:**
  *  get correlationID correctly on woovi parcelado (#1331) (804c5495)
  *  add more compability with hpos on parcelado webhook (#1324) (b925382d)
  *  add more support for hpos on crediary webhook (#1323) (8d22eab8)
  *  use woo api for hpos compatibility on pix gateway (#1322) (25e39b68)
  *  bring back webhook signature validation (#1314) (de25b41d)
  *  support hpos on woovi parcelado (#1313) (1b465da6)
  *  hpos crediary (#1312) (77d51349)
  *  return order id on pix gateway's webhook for the sake of debugging (#1311) (ac95d4ed)
  *  get order using woo API on pix gateway (#1310) (f0a4b27d)
* **order-detail:**
  *  unique gateway on woovi parcelado (#1329) (c360c367)
  *  check if gateway if crediary (#1328) (7e031755)
  *  only show qrcode if gateway is the current on pix (#1327) (6220412a)
  *  show qrcode when myaccount postname is non english and support hpos on crediary (#1320) (3ad3d92a)
  *  display qrcode when postname is non-english and support hpos on parcelado (#1319) (416d7176)
* **woo:**  declare hpos compability (#1321) (7c9f4d9d)
* **qrcode:**  show qrcode on non-english account pages and support hpos (#1318) (ad28e035)
* **hpos:**  add support for hpos on checkout (#1306) (136a9608)
* **thank-you:**  remove unused fields (#1304) (071809fa)
* **settings:**
  *  improve crediary description (#1282) (19a78ba3)
  *  disable temporarily 1click (#1281) (7d9340f8)
* **checkout:**
  *  fixed parameters on redirect url (#1271) (f65c75aa)
  *  make complement optional on normal pix (#1214) (285ec6e8)

##### Refactors

* **parcelado:**  drop unused global (#1317) (c417efac)
* **pix:**  avoid unused globals (#1316) (eb61d988)
* **webhook:**
  *  drop duplicated order existing check (#1315) (8589949e)
  *  drop unused class (#1309) (3aad5287)

#### 2.10.3 (2023-11-03)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint-plugin-jsx-a11y from 6.7.1 to 6.8.0 (#1340) (d1c23079)
  *  bump @types/react from 18.2.33 to 18.2.34 (#1339) (c6cc32d4)
  *  bump @types/react from 18.2.32 to 18.2.33 (#1333) (af4e2143)
  *  bump eslint-plugin-import from 2.28.1 to 2.29.0 (#1303) (04eb5af6)
  *  bump @types/react from 18.2.31 to 18.2.32 (#1330) (6d8f6cc8)
  *  bump eslint-import-resolver-webpack (#1302) (2ac0e514)
  *  bump @types/jquery from 3.5.24 to 3.5.25 (#1301) (970afb7e)
  *  bump @types/react from 18.2.30 to 18.2.31 (#1300) (fac10386)
  *  bump @types/react from 18.2.28 to 18.2.30 (#1298) (0c520afc)
  *  bump @types/unused-files-webpack-plugin (#1296) (f6e19ac4)
* **change-log:**
  *  v2.10.2 (#1338) (dce42a35)
  *  v2.10.1 (#1332) (8f41105f)
  *  v2.10.0 (#1295) (bbd3ac8a)

##### New Features

* **pix:**  add order id redirect variable (#1342) (9390d9ae)
* **thankyou:**  log data (#1305) (2ce809db)

##### Bug Fixes

* **parcelado:**
  *  idempotent inicialization (#1337) (85d747dd)
  *  remove unexpected brace (#1325) (3efd3be2)
  *  hpos (#1308) (406e9fed)
* **crediary:**
  *  idempotent inicialization (#1336) (283ba3ba)
  *  hpos (#1307) (f23b4e95)
* **pix:**
  *  idempotency (#1335) (c0733cf8)
  *  remove order id (#1326) (6382653b)
* **readme:**  changelog (#1334) (bdb14650)
* **webhook:**
  *  get correlationID correctly on woovi parcelado (#1331) (804c5495)
  *  add more compability with hpos on parcelado webhook (#1324) (b925382d)
  *  add more support for hpos on crediary webhook (#1323) (8d22eab8)
  *  use woo api for hpos compatibility on pix gateway (#1322) (25e39b68)
  *  bring back webhook signature validation (#1314) (de25b41d)
  *  support hpos on woovi parcelado (#1313) (1b465da6)
  *  hpos crediary (#1312) (77d51349)
  *  return order id on pix gateway's webhook for the sake of debugging (#1311) (ac95d4ed)
  *  get order using woo API on pix gateway (#1310) (f0a4b27d)
* **order-detail:**
  *  unique gateway on woovi parcelado (#1329) (c360c367)
  *  check if gateway if crediary (#1328) (7e031755)
  *  only show qrcode if gateway is the current on pix (#1327) (6220412a)
  *  show qrcode when myaccount postname is non english and support hpos on crediary (#1320) (3ad3d92a)
  *  display qrcode when postname is non-english and support hpos on parcelado (#1319) (416d7176)
* **woo:**  declare hpos compability (#1321) (7c9f4d9d)
* **qrcode:**  show qrcode on non-english account pages and support hpos (#1318) (ad28e035)
* **hpos:**  add support for hpos on checkout (#1306) (136a9608)
* **thank-you:**  remove unused fields (#1304) (071809fa)

##### Refactors

* **parcelado:**  drop unused global (#1317) (c417efac)
* **pix:**  avoid unused globals (#1316) (eb61d988)
* **webhook:**
  *  drop duplicated order existing check (#1315) (8589949e)
  *  drop unused class (#1309) (3aad5287)

#### 2.10.2 (2023-10-31)

##### Build System / Dependencies

* **deps-dev:**  bump @types/react from 18.2.32 to 18.2.33 (#1333) (af4e2143)
* **change-log:**  v2.10.1 (#1332) (8f41105f)

##### Bug Fixes

* **parcelado:**  idempotent inicialization (#1337) (85d747dd)
* **crediary:**  idempotent inicialization (#1336) (283ba3ba)
* **pix:**  idempotency (#1335) (c0733cf8)
* **readme:**  changelog (#1334) (bdb14650)

#### 2.10.1 (2023-10-26)

#### 2.10.0 (2023-10-19)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @types/jquery from 3.5.22 to 3.5.24 (#1293) (f759e60c)
  *  bump @types/react-dom from 18.2.13 to 18.2.14 (#1294) (b0b23054)
  *  bump @types/koa from 2.13.9 to 2.13.10 (#1287) (1bddb454)
  *  bump @types/styled-components from 5.1.28 to 5.1.29 (#1291) (0ae91ef3)
  *  bump @types/uuid from 9.0.5 to 9.0.6 (#1292) (e25a24a4)
  *  bump @types/styled-system from 5.1.19 to 5.1.20 (#1290) (a3e00158)
  *  bump @types/qrcode.react from 1.0.3 to 1.0.4 (#1289) (ef7dc279)
  *  bump @types/webpack-plugin-serve from 1.4.3 to 1.4.4 (#1288) (8a1a8704)
  *  bump @types/isomorphic-fetch from 0.0.37 to 0.0.38 (#1285) (ef18ce8c)
  *  bump @types/rebass from 4.0.11 to 4.0.12 (#1286) (7b9fd957)
  *  bump @types/koa-static from 4.0.2 to 4.0.3 (#1284) (a6e4c0d2)
  *  bump @types/hard-source-webpack-plugin (#1283) (600fa163)
  *  bump @types/dotenv-safe from 8.1.3 to 8.1.4 (#1278) (d83c96fd)
  *  bump @types/dotenv-webpack from 7.0.4 to 7.0.6 (#1277) (5ed54ea2)
  *  bump @types/core-js from 2.5.6 to 2.5.7 (#1276) (42a4581a)
  *  bump @types/babel__core from 7.20.2 to 7.20.3 (#1275) (0d8a2b32)
  *  bump esbuild from 0.19.4 to 0.19.5 (#1274) (34a74d81)
* **change-log:**  v2.9.1 (#1273) (572c835f)

##### Chores

* **pack:**  add pix crediary gateway to packer script (#1280) (5fe11b74)

##### New Features

* **payment-gateway:**  add pix crediary (#1279) (54378e8a)

##### Bug Fixes

* **settings:**
  *  improve crediary description (#1282) (19a78ba3)
  *  disable temporarily 1click (#1281) (7d9340f8)

#### 2.9.1 (2023-10-17)

#### 2.9.0 (2023-10-09)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @types/react-dom from 18.2.10 to 18.2.11 (#1256) (509c72cf)
  *  bump @types/jquery from 3.5.21 to 3.5.22 (#1255) (ee988695)
  *  bump @types/uuid from 9.0.4 to 9.0.5 (#1254) (575b8260)
  *  bump @types/react from 18.2.24 to 18.2.25 (#1250) (71eb7af9)
  *  bump @types/jquery from 3.5.20 to 3.5.21 (#1251) (9207d866)
  *  bump @types/react-dom from 18.2.8 to 18.2.10 (#1249) (6d2d61ee)
  *  bump @types/react from 18.2.23 to 18.2.24 (#1248) (92f57d89)
  *  bump @types/react-dom from 18.2.7 to 18.2.8 (#1246) (66c3fa5c)
  *  bump esbuild from 0.19.3 to 0.19.4 (#1247) (9767e8b4)
  *  bump @types/rebass from 4.0.10 to 4.0.11 (#1245) (af1bcedb)
  *  bump @types/jquery from 3.5.19 to 3.5.20 (#1244) (bc75d5d5)
  *  bump @types/isomorphic-fetch from 0.0.36 to 0.0.37 (#1243) (5dd9573f)
  *  bump @types/react from 18.2.22 to 18.2.23 (#1242) (1bbac76c)
  *  bump @babel/preset-typescript from 7.22.15 to 7.23.0 (#1241) (16a7d490)
  *  bump @types/styled-components from 5.1.27 to 5.1.28 (#1240) (66fef4b3)
  *  bump @types/webpack-plugin-serve from 1.4.2 to 1.4.3 (#1239) (dd069d63)
  *  bump @octokit/rest from 20.0.1 to 20.0.2 (#1238) (6da084d5)
  *  bump @types/styled-system from 5.1.17 to 5.1.18 (#1237) (91969ba5)
  *  bump eslint-import-resolver-typescript (#1236) (fa6bf8e4)
  *  bump simple-git from 3.19.1 to 3.20.0 (#1234) (fe0bbdcf)
  *  bump @types/dotenv-safe from 8.1.2 to 8.1.3 (#1232) (b009d75a)
  *  bump eslint-plugin-cypress from 2.14.0 to 2.15.1 (#1231) (b2a25eec)
  *  bump @types/react from 18.2.21 to 18.2.22 (#1230) (67b82463)
  *  bump @types/babel__core from 7.20.1 to 7.20.2 (#1229) (18a85901)
  *  bump @testing-library/user-event from 14.5.0 to 14.5.1 (#1228) (d7b1d28b)
  *  bump @types/hard-source-webpack-plugin (#1227) (72c1a2c2)
  *  bump @testing-library/dom from 9.3.1 to 9.3.3 (#1225) (fe8a827d)
  *  bump @types/jquery from 3.5.18 to 3.5.19 (#1224) (6b72055a)
  *  bump esbuild-register from 3.4.2 to 3.5.0 (#1223) (2ec48863)
  *  bump @testing-library/user-event from 14.4.3 to 14.5.0 (#1222) (9d97d1c2)
  *  bump @types/koa from 2.13.8 to 2.13.9 (#1221) (c063ea60)
  *  bump @types/uuid from 9.0.3 to 9.0.4 (#1220) (d8b0a0e1)
* **change-log:**  v2.8.1 (#1219) (6abb33a0)

##### New Features

* **checkout:**  redirect user to another page if option is provided (#1253) (5cb25a0e)
* **settings:**  add redirect url after charge is paid option (#1252) (b9456e4a)

#### 2.8.1 (2023-09-14)

##### Build System / Dependencies

* **deps-dev:**
  *  bump jest-environment-jsdom from 29.6.4 to 29.7.0 (#1217) (8d070876)
  *  bump babel-jest from 29.6.4 to 29.7.0 (#1216) (173ab521)
  *  bump esbuild from 0.19.2 to 0.19.3 (#1218) (2aff25c1)
  *  bump jest from 29.6.4 to 29.7.0 (#1215) (37f6c75a)
  *  bump @babel/plugin-proposal-export-default-from (#1212) (01454cd8)
  *  bump eslint from 8.48.0 to 8.49.0 (#1211) (8d9c4806)
  *  bump @types/styled-components from 5.1.26 to 5.1.27 (#1210) (dc852eae)
  *  bump @babel/preset-env from 7.22.14 to 7.22.15 (#1202) (26740620)
  *  bump @babel/preset-typescript from 7.22.11 to 7.22.15 (#1206) (8e314736)
  *  bump @babel/plugin-transform-runtime (#1203) (1737232d)
  *  bump @types/core-js from 2.5.5 to 2.5.6 (#1205) (ee3987ce)
  *  bump @babel/plugin-transform-typescript (#1204) (9880aa71)
  *  bump @babel/preset-react from 7.22.5 to 7.22.15 (#1201) (605d3beb)
  *  bump @types/jquery from 3.5.17 to 3.5.18 (#1200) (2bf70c32)
  *  bump @types/uuid from 9.0.2 to 9.0.3 (#1197) (f6a226bb)
  *  bump @types/qrcode.react from 1.0.2 to 1.0.3 (#1199) (6bdf7232)
  *  bump @babel/preset-env from 7.22.10 to 7.22.14 (#1198) (c96c4522)
  *  bump @types/unused-files-webpack-plugin (#1196) (1e30a131)

##### New Features

* **checkout:**  send address when using normal pix (#1209) (abe76e89)
*  add oneclick v2 button (#1207) (70150af4)

##### Bug Fixes

* **checkout:**  make complement optional on normal pix (#1214) (285ec6e8)

#### 2.8.0 (2023-08-29)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint-plugin-compat from 4.1.4 to 4.2.0 (#1193) (fe875027)
  *  bump eslint from 8.47.0 to 8.48.0 (#1191) (eeed6bd2)
  *  bump @babel/plugin-transform-typescript (#1190) (9bc4daf4)
  *  bump jest-environment-jsdom from 29.6.3 to 29.6.4 (#1189) (5d13b7e8)
  *  bump babel-jest from 29.6.3 to 29.6.4 (#1187) (dfb79b8a)
  *  bump jest from 29.6.3 to 29.6.4 (#1186) (7b606d2a)
  *  bump typescript from 5.1.6 to 5.2.2 (#1185) (47deb51a)
  *  bump @babel/preset-typescript from 7.22.5 to 7.22.11 (#1184) (79d5c447)
  *  bump @types/styled-system from 5.1.16 to 5.1.17 (#1182) (a77804c9)
  *  bump @types/jquery from 3.5.16 to 3.5.17 (#1181) (51b984e5)
  *  bump @types/react from 18.2.20 to 18.2.21 (#1180) (7839b7ec)
  *  bump babel-jest from 29.6.2 to 29.6.3 (#1178) (85abf179)
  *  bump jest-environment-jsdom from 29.6.2 to 29.6.3 (#1179) (b483a1cf)
  *  bump jest from 29.6.2 to 29.6.3 (#1177) (cf0c1d2d)
  *  bump eslint-plugin-import from 2.28.0 to 2.28.1 (#1174) (a6cf60b6)
  *  bump eslint-import-resolver-webpack (#1173) (f7d1678d)
  *  bump eslint-import-resolver-webpack (#1171) (effc4a2e)
  *  bump @prettier/plugin-php from 0.19.6 to 0.19.7 (#1170) (7e8ea95e)
  *  bump eslint-plugin-react from 7.33.1 to 7.33.2 (#1169) (2591c58b)
  *  bump @pmmmwh/react-refresh-webpack-plugin (#1167) (c457dea3)
  *  bump esbuild from 0.19.1 to 0.19.2 (#1166) (ee81cc0e)
  *  bump esbuild from 0.19.0 to 0.19.1 (#1164) (470bb309)
  *  bump eslint from 8.46.0 to 8.47.0 (#1162) (cb062388)

##### Bug Fixes

*  remove giftback (#1192) (b2829e68)

#### 2.7.1 (2023-08-10)

#### 2.7.0 (2023-08-10)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint-import-resolver-typescript (#1159) (34ef55f6)
  *  bump @types/react from 18.2.19 to 18.2.20 (#1158) (ecb96ce8)
  *  bump eslint-plugin-cypress from 2.13.3 to 2.14.0 (#1157) (8f3c5f55)
  *  bump @types/react from 18.2.18 to 18.2.19 (#1156) (190aa20f)
  *  bump eslint-import-resolver-webpack (#1155) (f91c8bf9)
  *  bump esbuild from 0.18.19 to 0.19.0 (#1154) (fb9f3af2)
  *  bump @babel/plugin-transform-typescript (#1152) (45bbdee8)
  *  bump @babel/preset-env from 7.22.9 to 7.22.10 (#1149) (258dc03b)
  *  bump esbuild from 0.18.18 to 0.18.19 (#1151) (f3751951)
  *  bump regenerator-runtime from 0.13.11 to 0.14.0 (#1150) (86e3b5f0)
  *  bump @babel/plugin-transform-runtime (#1148) (fd73108c)
  *  bump eslint-import-resolver-webpack (#1147) (c3914244)
  *  bump @types/eslint from 8.44.1 to 8.44.2 (#1146) (89f890ce)
  *  bump esbuild from 0.18.17 to 0.18.18 (#1144) (8f576924)
  *  bump eslint-config-prettier from 8.9.0 to 8.10.0 (#1143) (a382c534)
  *  bump @types/react from 18.2.17 to 18.2.18 (#1142) (d6e54776)
  *  bump eslint from 8.45.0 to 8.46.0 (#1141) (7c337427)
  *  bump eslint-plugin-import from 2.27.5 to 2.28.0 (#1140) (12729e19)
  *  bump @types/koa from 2.13.7 to 2.13.8 (#1139) (821f8c00)
  *  bump eslint-plugin-react from 7.33.0 to 7.33.1 (#1138) (5e9b550c)
  *  bump jest from 29.6.1 to 29.6.2 (#1136) (7cad4c33)
  *  bump jest-environment-jsdom from 29.6.1 to 29.6.2 (#1137) (c62ed116)
  *  bump eslint-config-prettier from 8.8.0 to 8.9.0 (#1135) (24994089)
  *  bump babel-jest from 29.6.1 to 29.6.2 (#1134) (b814e442)
  *  bump @types/react from 18.2.16 to 18.2.17 (#1133) (a6c2f1f7)
  *  bump esbuild from 0.18.16 to 0.18.17 (#1132) (de302aeb)
  *  bump @types/eslint from 8.44.0 to 8.44.1 (#1131) (1692c688)
  *  bump @types/koa from 2.13.6 to 2.13.7 (#1130) (9acef4c8)
  *  bump @types/react from 18.2.15 to 18.2.16 (#1129) (f083e91e)
  *  bump @types/testing-library__jest-dom (#1128) (5404d477)
  *  bump esbuild from 0.18.15 to 0.18.16 (#1127) (ea704bf0)
  *  bump eslint-plugin-react from 7.32.2 to 7.33.0 (#1126) (5df3ced0)
  *  bump esbuild from 0.18.14 to 0.18.15 (#1125) (41514fef)

##### Bug Fixes

* **pack:**  bring back assets (b8a502d2)

#### 2.6.2 (2023-07-19)

##### Bug Fixes

* **class:**  class and links (8dcd9765)
* **filename:**  filename (17035db7)

#### 2.6.1 (2023-07-19)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint from 8.44.0 to 8.45.0 (#1115) (4337caaa)
  *  bump @testing-library/jest-dom from 5.16.5 to 5.17.0 (#1118) (ce3e0ee7)
  *  bump webpack from 5.88.1 to 5.88.2 (#1117) (f942ed09)
  *  bump @types/react from 18.2.14 to 18.2.15 (#1116) (882df45c)
  *  bump esbuild from 0.18.12 to 0.18.14 (#1114) (ab08f958)
  *  bump babel-loader from 9.1.2 to 9.1.3 (#1098) (a37c0366)
  *  bump @babel/plugin-transform-typescript (#1101) (6dafbd05)
  *  bump eslint and @types/eslint (a315bb52)
  *  bump @octokit/rest from 19.0.13 to 20.0.1 (58c3c8e8)
  *  bump @babel/preset-env from 7.22.6 to 7.22.9 (#1100) (91eadde9)
  *  bump @typescript-eslint/eslint-plugin (#1099) (b554d4c8)
  *  bump jest from 29.6.0 to 29.6.1 (#1096) (0c0e785c)
  *  bump semver from 7.5.3 to 7.5.4 (#1103) (a3683d3e)
  *  bump @types/react-dom from 18.2.6 to 18.2.7 (#1102) (be9f59ac)
  *  bump @typescript-eslint/parser from 5.61.0 to 5.62.0 (#1097) (4ef0128f)
  *  bump @types/testing-library__jest-dom (#1095) (4a41b9a5)
  *  bump jest-environment-jsdom from 29.6.0 to 29.6.1 (#1094) (8c5c6f11)
  *  bump @babel/plugin-transform-runtime (#1093) (4d7b93fc)
  *  bump esbuild from 0.18.11 to 0.18.12 (#1092) (76bd5d79)
  *  bump babel-jest from 29.6.0 to 29.6.1 (#1091) (7523e7aa)
  *  bump jest from 29.5.0 to 29.6.0 (#1085) (771ebceb)
  *  bump @babel/plugin-transform-runtime (#1089) (e9831ea7)
  *  bump @typescript-eslint/eslint-plugin (#1088) (db39aa97)
  *  bump babel-jest from 29.5.0 to 29.6.0 (#1084) (9d46c380)
  *  bump @babel/preset-env from 7.22.5 to 7.22.6 (#1087) (44f3ac9f)
  *  bump jest-environment-jsdom from 29.5.0 to 29.6.0 (#1086) (89a7c6dc)
  *  bump @typescript-eslint/parser from 5.60.1 to 5.61.0 (#1083) (32eb6c46)
  *  bump webpack from 5.87.0 to 5.88.1 (#1082) (8101afd7)
  *  bump simple-git from 3.19.0 to 3.19.1 (#1079) (62082639)
  *  bump @typescript-eslint/eslint-plugin (#1076) (e2272efe)
  *  bump @types/react from 18.2.13 to 18.2.14 (#1081) (c29f5a2f)
  *  bump esbuild from 0.18.6 to 0.18.11 (#1080) (3c90f3a7)
  *  bump typescript from 5.1.3 to 5.1.6 (#1078) (1cdb67bf)
  *  bump @typescript-eslint/parser from 5.60.0 to 5.60.1 (#1075) (79a6651b)
  *  bump semver from 7.5.2 to 7.5.3 (#1074) (ee290c6a)
  *  bump lint-staged from 13.2.2 to 13.2.3 (#1073) (2ca00821)
  *  bump @typescript-eslint/eslint-plugin (#1071) (2d95b55e)
  *  bump @types/react-dom from 18.2.5 to 18.2.6 (#1070) (408d3785)
  *  bump @babel/preset-typescript from 7.21.5 to 7.22.5 (#1072) (6467a5da)
  *  bump @typescript-eslint/parser from 5.59.11 to 5.60.0 (#1069) (9ec069dd)
  *  bump @types/react from 18.2.12 to 18.2.13 (#1068) (d528bbdb)
  *  bump esbuild from 0.18.4 to 0.18.6 (#1067) (c80fd76a)
  *  bump @babel/plugin-transform-typescript (#1062) (d2e5584c)
  *  bump @babel/plugin-transform-runtime (#1060) (76f62e65)
  *  bump @types/react from 18.2.9 to 18.2.12 (#1064) (4755410d)
  *  bump @babel/preset-env from 7.22.4 to 7.22.5 (#1059) (0c2bc287)
  *  bump @typescript-eslint/eslint-plugin (#1063) (bc911223)
  *  bump @prettier/plugin-php from 0.19.5 to 0.19.6 (#1056) (f7e36b04)
  *  bump @babel/plugin-proposal-export-default-from (#1066) (a6df26cc)
  *  bump webpack from 5.86.0 to 5.87.0 (#1065) (ee710756)
  *  bump esbuild from 0.17.19 to 0.18.4 (#1061) (585e5235)
  *  bump @babel/preset-react from 7.22.3 to 7.22.5 (#1058) (2b99aec0)
  *  bump @babel/plugin-transform-react-jsx-source (#1057) (5f82cf82)
  *  bump @octokit/rest from 19.0.11 to 19.0.13 (#1055) (c3e940da)
  *  bump @types/uuid from 9.0.1 to 9.0.2 (#1054) (2c627143)
  *  bump semver from 7.5.1 to 7.5.2 (#1053) (4f609014)
  *  bump @types/react-dom from 18.2.4 to 18.2.5 (#1052) (d5363c2a)
  *  bump @testing-library/dom from 9.3.0 to 9.3.1 (#1051) (7b704a12)
  *  bump @typescript-eslint/parser from 5.59.9 to 5.59.11 (#1050) (c7a96a7d)
  *  bump html-webpack-plugin from 5.5.1 to 5.5.3 (#1048) (7739f861)
  *  bump webpack-dev-server from 4.15.0 to 4.15.1 (#1047) (0280ca5d)
  *  bump webpack from 5.85.1 to 5.86.0 (#1046) (77361bd6)
  *  bump @types/react from 18.2.8 to 18.2.9 (#1045) (98b172e3)
  *  bump @typescript-eslint/parser from 5.59.8 to 5.59.9 (#1044) (e8c1e922)
  *  bump @typescript-eslint/eslint-plugin (#1043) (6d9e9b50)
  *  bump webpack from 5.85.0 to 5.85.1 (#1042) (f36b647f)
  *  bump @types/react from 18.2.7 to 18.2.8 (#1041) (04e48438)
  *  bump eslint from 8.41.0 to 8.42.0 (#1039) (c4082735)
  *  bump typescript from 5.0.4 to 5.1.3 (#1038) (7916303d)
  *  bump @typescript-eslint/parser from 5.59.7 to 5.59.8 (#1033) (0c24732e)
  *  bump @babel/plugin-transform-runtime (#1037) (db952e2e)
  *  bump webpack from 5.84.1 to 5.85.0 (#1036) (4932332b)
  *  bump @types/prettier from 2.7.2 to 2.7.3 (#1035) (18569a77)
  *  bump @babel/preset-env from 7.22.2 to 7.22.4 (#1034) (c9f7be61)
  *  bump @typescript-eslint/eslint-plugin (#1032) (ca71f8cf)
  *  bump @types/dotenv-webpack from 7.0.3 to 7.0.4 (#1028) (ecba0a32)
  *  bump @typescript-eslint/parser from 5.59.6 to 5.59.7 (#1027) (24dca216)
  *  bump @babel/plugin-transform-runtime (#1030) (202d6a87)
  *  bump @babel/preset-react from 7.18.6 to 7.22.3 (#1020) (b576c5da)
  *  bump @babel/preset-env from 7.21.5 to 7.22.2 (#1022) (30540e02)
  *  bump webpack from 5.83.1 to 5.84.1 (#1031) (46b28a25)
  *  bump @prettier/plugin-php from 0.19.4 to 0.19.5 (#1029) (178736e4)
  *  bump css-loader from 6.7.4 to 6.8.1 (#1026) (69b9a391)
  *  bump webpack-merge from 5.8.0 to 5.9.0 (#1025) (ec3813fc)
  *  bump @typescript-eslint/eslint-plugin (#1024) (55502864)
  *  bump @types/testing-library__jest-dom (#1023) (d886ebc7)
  *  bump @types/react from 18.2.6 to 18.2.7 (#1021) (ec66607c)
  *  bump @types/eslint from 8.37.0 to 8.40.0 (#1019) (2230afdb)
  *  bump simple-git from 3.18.0 to 3.19.0 (#1018) (35f685e7)
  *  bump @babel/plugin-transform-typescript (#1017) (1e2647f5)
  *  bump @types/babel__core from 7.20.0 to 7.20.1 (#1016) (35a640a7)
  *  bump webpack from 5.82.1 to 5.83.1 (#1011) (6e53a070)
  *  bump @typescript-eslint/parser from 5.59.5 to 5.59.6 (#1013) (140a7033)
  *  bump style-loader from 3.3.2 to 3.3.3 (#1014) (eaf470de)
  *  bump eslint from 8.40.0 to 8.41.0 (#1015) (ac015240)
  *  bump @typescript-eslint/eslint-plugin (#1012) (3f4bc652)
  *  bump css-loader from 6.7.3 to 6.7.4 (#1010) (5b63808b)
  *  bump terser-webpack-plugin from 5.3.8 to 5.3.9 (#1009) (83166ef4)
  *  bump @octokit/rest from 19.0.8 to 19.0.11 (#1008) (6777dfe1)
  *  bump @octokit/rest from 19.0.7 to 19.0.8 (#1002) (c23f4fa3)
  *  bump @typescript-eslint/parser from 5.59.2 to 5.59.5 (#1007) (4c3f344a)
  *  bump semver from 7.5.0 to 7.5.1 (#1006) (81daa79e)
  *  bump esbuild from 0.17.18 to 0.17.19 (#1005) (d6a9e347)
  *  bump @typescript-eslint/eslint-plugin (#1004) (3b25af9d)
  *  bump webpack from 5.82.0 to 5.82.1 (#1003) (01b04e83)
  *  bump @testing-library/dom from 9.2.0 to 9.3.0 (#1001) (bbf03ac7)
  *  bump @types/react-dom from 18.2.3 to 18.2.4 (#999) (0cf4044a)
  *  bump webpack-dev-server from 4.13.3 to 4.15.0 (#1000) (8977c710)
  *  bump @types/react from 18.2.2 to 18.2.6 (#998) (eee058c7)
  *  bump eslint from 8.39.0 to 8.40.0 (#997) (55790294)
  *  bump terser-webpack-plugin from 5.3.7 to 5.3.8 (#996) (162baf2c)
  *  bump @types/react from 18.2.0 to 18.2.2 (#995) (235bf0bd)
  *  bump @typescript-eslint/parser from 5.59.1 to 5.59.2 (#993) (e473ac71)
  *  bump @types/react-dom from 18.2.1 to 18.2.3 (#994) (940866d9)
  *  bump webpack from 5.81.0 to 5.82.0 (#992) (e0b5d1c1)
  *  bump @typescript-eslint/eslint-plugin (#991) (b4ec6515)
* **change-log:**  v2.6.0 (#990) (1417e4a7)

##### Chores

* **config:**
  *  config (e29bb74e)
  *  config (7e668535)
* **abspath:**  bring back (f7ec7aa2)
* **settings:**  pix and parcelado (f5271ab4)
* **openpix:**  description (04c372eb)
* **class:**  class (c7fa7d7b)

##### New Features

* **woo:**  block refund (acaa5092)
* **customer:**  address (493a9e31)
* **parc:**  stuff (8664b6a0)
* **webhook:**
  *  create dnpoint (#1110) (2ca2c9e1)
  *  duplicate first (2f55055d)
  *  starting class webhook (71392bfb)
* **config:**  normalizing (34ae801a)
* **appid:**  inherit from pix class (1dbd341e)
* **env:**  prod (5f385bf1)
* **woovi-parcelado:**  woovi parceldo (1e97ba88)
* **woovi-parc:**  try woovi parcelado (27b23fcf)

##### Bug Fixes

* **address:**  typo (6915dd39)
* **webhook:**  update status when config (#1112) (dcd3ef8f)
* **parcelado:**  appid process payment (9c5db90b)

#### 2.6.0 (2023-05-02)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @types/react-dom from 18.0.11 to 18.2.1 (#987) (f1428ae9)
  *  bump @typescript-eslint/eslint-plugin (#985) (2fbfb300)
  *  bump @babel/preset-typescript from 7.21.4 to 7.21.5 (#984) (dd077286)
  *  bump webpack from 5.80.0 to 5.81.0 (#986) (c1d6f02a)
  *  bump @babel/preset-env from 7.21.4 to 7.21.5 (#983) (1919f3b6)
  *  bump @types/react from 18.0.38 to 18.2.0 (#982) (eb616f24)
  *  bump @typescript-eslint/parser from 5.59.0 to 5.59.1 (#981) (0aa7c6a2)
  *  bump lint-staged from 13.2.1 to 13.2.2 (#980) (1b162cbf)
  *  bump eslint-plugin-cypress from 2.13.2 to 2.13.3 (#979) (27f11a98)
  *  bump simple-git from 3.17.0 to 3.18.0 (#978) (74d0e8dc)
* **change-log:**  v2.5.0 (#976) (4780a799)

##### New Features

* **refund:**
  *  return error from body (#989) (ebe64a87)
  *  add comment (#988) (a2f8764c)

##### Bug Fixes

* **refund:**  fix code in error log (#977) (9f6f55ad)

#### 2.5.0 (2023-04-27)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint from 8.38.0 to 8.39.0 (#971) (d8259111)
  *  bump esbuild from 0.17.17 to 0.17.18 (#970) (3c0a3887)
  *  bump @types/react from 18.0.37 to 18.0.38 (#969) (18ee923a)
  *  bump webpack from 5.79.0 to 5.80.0 (#968) (9e519415)
  *  bump prettier from 2.8.7 to 2.8.8 (#967) (a180c355)
  *  bump @typescript-eslint/eslint-plugin (#962) (84b15959)
  *  bump @types/react from 18.0.35 to 18.0.37 (#961) (4dfa8154)
  *  bump @typescript-eslint/parser from 5.58.0 to 5.59.0 (#960) (1ad9b62d)
  *  bump semver from 7.4.0 to 7.5.0 (#959) (34ad6ccf)
  *  bump html-webpack-plugin from 5.5.0 to 5.5.1 (#957) (3f6847ee)
  *  bump webpack-dev-server from 4.13.2 to 4.13.3 (#956) (b4322413)
  *  bump esbuild from 0.17.16 to 0.17.17 (#955) (57f0ba22)
  *  bump webpack from 5.78.0 to 5.79.0 (#950) (6bb47830)
  *  bump @typescript-eslint/parser from 5.57.1 to 5.58.0 (#951) (6cab8802)
  *  bump semver from 7.3.8 to 7.4.0 (#953) (fc02f3b2)
  *  bump esbuild from 0.17.15 to 0.17.16 (#952) (05cafcda)
  *  bump @types/react from 18.0.33 to 18.0.35 (#949) (cd272750)
  *  bump @typescript-eslint/eslint-plugin (#948) (32f992db)
  *  bump eslint-plugin-compat from 4.1.2 to 4.1.4 (#940) (668137e6)
  *  bump lint-staged from 13.2.0 to 13.2.1 (#939) (8b52133a)
  *  bump typescript from 5.0.3 to 5.0.4 (#938) (287872d8)
  *  bump eslint from 8.37.0 to 8.38.0 (#937) (b10b40c8)
  *  bump webpack from 5.77.0 to 5.78.0 (#935) (f85e0e16)
  *  bump eslint-import-resolver-typescript (#936) (51a7a1a5)
  *  bump @typescript-eslint/eslint-plugin (#932) (e161a001)
  *  bump @types/react from 18.0.32 to 18.0.33 (#933) (fc2e8f6f)
  *  bump @typescript-eslint/parser from 5.57.0 to 5.57.1 (#931) (4f64fcee)
  *  bump @babel/preset-typescript from 7.21.0 to 7.21.4 (#917) (c40e2fb7)
  *  bump @babel/plugin-transform-runtime (#919) (74a37c55)
  *  bump webpack-dev-server from 4.13.1 to 4.13.2 (#918) (8bf65cc7)
  *  bump @types/react from 18.0.31 to 18.0.32 (#916) (a52e2850)
  *  bump @babel/preset-env from 7.20.2 to 7.21.4 (#915) (247a10eb)
  *  bump typescript from 5.0.2 to 5.0.3 (#913) (706aab1b)
  *  bump eslint and @types/eslint (76673930)
  *  bump @typescript-eslint/eslint-plugin (#910) (5d5693ab)
  *  bump @types/koa from 2.13.5 to 2.13.6 (#911) (e4a30f6a)
  *  bump eslint-import-resolver-typescript (#909) (66e0413b)
  *  bump webpack from 5.76.3 to 5.77.0 (#908) (5f3b5e78)
  *  bump @types/react from 18.0.29 to 18.0.31 (#907) (9fc59343)
  *  bump eslint-plugin-cypress from 2.12.1 to 2.13.2 (#905) (0dd444ad)
  *  bump @typescript-eslint/parser from 5.56.0 to 5.57.0 (#904) (8883eedd)
  *  bump prettier from 2.8.6 to 2.8.7 (#902) (74964d19)
  *  bump @testing-library/dom from 9.0.1 to 9.2.0 (#901) (08822faf)
  *  bump @types/react from 18.0.28 to 18.0.29 (#900) (edc89ae8)
  *  bump webpack from 5.76.2 to 5.76.3 (#899) (aa81257e)
  *  bump @typescript-eslint/parser from 5.55.0 to 5.56.0 (#897) (8895afe4)
  *  bump eslint-config-prettier from 8.7.0 to 8.8.0 (#898) (fbc4a6d5)
  *  bump prettier from 2.8.5 to 2.8.6 (#896) (5d95ddcd)
  *  bump @typescript-eslint/eslint-plugin (#895) (67ad03fd)
  *  bump typescript from 4.9.5 to 5.0.2 (72085038)
  *  bump @babel/plugin-transform-runtime (#889) (6463f0d2)
  *  bump @testing-library/dom from 8.17.1 to 9.0.1 (eadcd2ee)
  *  bump eslint and @types/eslint (0dafda0d)
  *  bump style-loader from 3.3.1 to 3.3.2 (#891) (eb2e9489)
  *  bump webpack-dev-server from 4.10.0 to 4.13.1 (#890) (7c7cee55)
  *  bump jest-environment-jsdom from 29.3.1 to 29.5.0 (#888) (387e5066)
  *  bump @octokit/rest from 19.0.5 to 19.0.7 (#887) (5762b6b5)
  *  bump @babel/plugin-transform-react-jsx-source (#885) (9270675a)
  *  bump eslint-config-prettier from 8.5.0 to 8.7.0 (#884) (0155476e)
  *  bump jest from 29.3.1 to 29.5.0 (#867) (1f9e6401)
  *  bump @babel/plugin-transform-typescript (#881) (8c61184e)
  *  bump eslint-plugin-react from 7.31.1 to 7.32.2 (#880) (222edb2b)
  *  bump npmlog from 6.0.2 to 7.0.1 (269bedd8)
  *  bump terser-webpack-plugin from 5.3.6 to 5.3.7 (#878) (cc59a540)
  *  bump @typescript-eslint/parser from 5.35.1 to 5.55.0 (#876) (71d3dfd3)
  *  bump prettier from 2.8.3 to 2.8.4 (#871) (647b257c)
  *  bump simple-git from 3.13.0 to 3.17.0 (#875) (9d438125)
  *  bump @types/react-dom from 18.0.6 to 18.0.11 (#874) (84e5dd80)
  *  bump @types/unused-files-webpack-plugin (#873) (22d04c82)
  *  bump @prettier/plugin-php from 0.19.3 to 0.19.4 (#868) (6ccc0747)
  *  bump webpack from 5.75.0 to 5.76.2 (#863) (41efbfef)
  *  bump @typescript-eslint/eslint-plugin (#866) (90e32a0f)
  *  bump babel-jest from 29.3.1 to 29.5.0 (#865) (56b1c219)
  *  bump @babel/preset-typescript from 7.18.6 to 7.21.0 (#864) (7780bfaf)
  *  bump lint-staged from 13.1.0 to 13.2.0 (#862) (d57f943b)
  *  bump typescript from 4.7.4 to 4.9.5 (#861) (73a8ed61)
* **change-log:**
  *  v2.3.0 (#930) (bd3de157)
  *  v2.2.0 (#928) (cab483f2)
  *  v2.1.9 (#922) (cd838286)
  *  v2.1.8 (#920) (b742fc07)
  *  v2.1.7 (#854) (4e993008)

##### Chores

* **refactor:**  refactor how works the webhook event type (#965) (a36596cb)
* **esbuild:**  add esbuild to package.json to run script of release (#921) (e99243c2)

##### New Features

* **config:**  block not mergeable (#975) (939425a3)
* **refund:**
  *  add code to error logs (#974) (eb025e1c)
  *  add (#973) (ddbabaf4)
* **oneclick:**  add oneclick readme 2.4.0 (#972) (357668e3)
* **docs:**  update link of doc (#963) (b626839f)
* **one-click:**
  *  not register another appID if already have one (#946) (587a4eb8)
  *  one click uncomment code (#934) (462fc14d)
  *  configure appID and webhook (#914) (771327a9)
* **link:**
  *  register link (#945) (72f60393)
  *  move the link to the top (#944) (3bcc58cf)
  *  settings tab into woocommerce (#912) (14a33339)
* **links:**
  *  Add OpenPix documentation and registration links to plugin (#943) (a6398449)
  *  Add OpenPix documentation and registration links to plugin (#942) (f16e741b)
* **readme:**  readme (#929) (b89a7ec0)
* **release:**
  *  also add readme.txt (#927) (80c64f67)
  *  also updates readme.txt (#925) (3a90a29d)
  *  release v2.1.8 (#855) (9462e4a9)
* **auth:**  remove headers of webhook (#903) (726f05ec)
* **clean:**
  *  remove unused php code (f3c54a05)
  *  more (#857) (55d6ab8e)
  *  clean (#856) (23f021c1)
* **update:**
  *  update all (ad52969c)
  *  update all (8169f05c)
* **codeowners:**  add (#892) (fe7caecb)
* **assets:**  improve (#882) (f16a9a80)
* **security:**  add public key signature validation (#860) (62df4b5b)
* **version:**  v2.1.8 (#858) (d94106f4)

##### Bug Fixes

* **appid:**  fix appid check order (#964) (7032dec6)
* **link:**  fix blank (#958) (c5e54d04)
* **woo:**  remove wrong echo, fix entria/woovi#45982 (409a3ab7)
* **links:**  fix links (#947) (f7b14b45)
* **webhook-url:**  bring back the webhook url (#941) (b5f18a1f)
* **version:**  sync version of node and php (#923) (5c3e2593)
* **config:**  staging (#883) (beb8fc87)
* **config-version:**  fix the config and the version (#859) (63336b0f)

#### 2.4.0 (2023-04-20)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/eslint-plugin (#962) (84b15959)
  *  bump @types/react from 18.0.35 to 18.0.37 (#961) (4dfa8154)
  *  bump @typescript-eslint/parser from 5.58.0 to 5.59.0 (#960) (1ad9b62d)
  *  bump semver from 7.4.0 to 7.5.0 (#959) (34ad6ccf)
  *  bump html-webpack-plugin from 5.5.0 to 5.5.1 (#957) (3f6847ee)
  *  bump webpack-dev-server from 4.13.2 to 4.13.3 (#956) (b4322413)
  *  bump esbuild from 0.17.16 to 0.17.17 (#955) (57f0ba22)
  *  bump webpack from 5.78.0 to 5.79.0 (#950) (6bb47830)
  *  bump @typescript-eslint/parser from 5.57.1 to 5.58.0 (#951) (6cab8802)
  *  bump semver from 7.3.8 to 7.4.0 (#953) (fc02f3b2)
  *  bump esbuild from 0.17.15 to 0.17.16 (#952) (05cafcda)
  *  bump @types/react from 18.0.33 to 18.0.35 (#949) (cd272750)
  *  bump @typescript-eslint/eslint-plugin (#948) (32f992db)
  *  bump eslint-plugin-compat from 4.1.2 to 4.1.4 (#940) (668137e6)
  *  bump lint-staged from 13.2.0 to 13.2.1 (#939) (8b52133a)
  *  bump typescript from 5.0.3 to 5.0.4 (#938) (287872d8)
  *  bump eslint from 8.37.0 to 8.38.0 (#937) (b10b40c8)
  *  bump webpack from 5.77.0 to 5.78.0 (#935) (f85e0e16)
  *  bump eslint-import-resolver-typescript (#936) (51a7a1a5)
  *  bump @typescript-eslint/eslint-plugin (#932) (e161a001)
  *  bump @types/react from 18.0.32 to 18.0.33 (#933) (fc2e8f6f)
  *  bump @typescript-eslint/parser from 5.57.0 to 5.57.1 (#931) (4f64fcee)
* **change-log:**  v2.3.0 (#930) (bd3de157)

##### Chores

* **refactor:**  refactor how works the webhook event type (#965) (a36596cb)

##### New Features

* **docs:**  update link of doc (#963) (b626839f)
* **one-click:**
  *  not register another appID if already have one (#946) (587a4eb8)
  *  one click uncomment code (#934) (462fc14d)
* **link:**
  *  register link (#945) (72f60393)
  *  move the link to the top (#944) (3bcc58cf)
* **links:**
  *  Add OpenPix documentation and registration links to plugin (#943) (a6398449)
  *  Add OpenPix documentation and registration links to plugin (#942) (f16e741b)

##### Bug Fixes

* **appid:**  fix appid check order (#964) (7032dec6)
* **link:**  fix blank (#958) (c5e54d04)
* **woo:**  remove wrong echo, fix entria/woovi#45982 (409a3ab7)
* **links:**  fix links (#947) (f7b14b45)
* **webhook-url:**  bring back the webhook url (#941) (b5f18a1f)

#### 2.3.0 (2023-04-03)

##### Build System / Dependencies

* **change-log:**  v2.2.0 (#928) (cab483f2)

##### New Features

* **readme:**  readme (#929) (b89a7ec0)

#### 2.2.0 (2023-04-03)

##### Build System / Dependencies

* **change-log:**  v2.1.9 (#922) (cd838286)

##### New Features

* **release:**
  *  also add readme.txt (#927) (80c64f67)
  *  also updates readme.txt (#925) (3a90a29d)

##### Bug Fixes

* **version:**  sync version of node and php (#923) (5c3e2593)

#### 2.1.9 (2023-04-03)

##### Build System / Dependencies

* **change-log:**  v2.1.8 (#920) (b742fc07)

##### Chores

* **esbuild:**  add esbuild to package.json to run script of release (#921) (e99243c2)

#### 2.1.8 (2023-04-03)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @babel/preset-typescript from 7.21.0 to 7.21.4 (#917) (c40e2fb7)
  *  bump @babel/plugin-transform-runtime (#919) (74a37c55)
  *  bump webpack-dev-server from 4.13.1 to 4.13.2 (#918) (8bf65cc7)
  *  bump @types/react from 18.0.31 to 18.0.32 (#916) (a52e2850)
  *  bump @babel/preset-env from 7.20.2 to 7.21.4 (#915) (247a10eb)
  *  bump typescript from 5.0.2 to 5.0.3 (#913) (706aab1b)
  *  bump eslint and @types/eslint (76673930)
  *  bump @typescript-eslint/eslint-plugin (#910) (5d5693ab)
  *  bump @types/koa from 2.13.5 to 2.13.6 (#911) (e4a30f6a)
  *  bump eslint-import-resolver-typescript (#909) (66e0413b)
  *  bump webpack from 5.76.3 to 5.77.0 (#908) (5f3b5e78)
  *  bump @types/react from 18.0.29 to 18.0.31 (#907) (9fc59343)
  *  bump eslint-plugin-cypress from 2.12.1 to 2.13.2 (#905) (0dd444ad)
  *  bump @typescript-eslint/parser from 5.56.0 to 5.57.0 (#904) (8883eedd)
  *  bump prettier from 2.8.6 to 2.8.7 (#902) (74964d19)
  *  bump @testing-library/dom from 9.0.1 to 9.2.0 (#901) (08822faf)
  *  bump @types/react from 18.0.28 to 18.0.29 (#900) (edc89ae8)
  *  bump webpack from 5.76.2 to 5.76.3 (#899) (aa81257e)
  *  bump @typescript-eslint/parser from 5.55.0 to 5.56.0 (#897) (8895afe4)
  *  bump eslint-config-prettier from 8.7.0 to 8.8.0 (#898) (fbc4a6d5)
  *  bump prettier from 2.8.5 to 2.8.6 (#896) (5d95ddcd)
  *  bump @typescript-eslint/eslint-plugin (#895) (67ad03fd)
  *  bump typescript from 4.9.5 to 5.0.2 (72085038)
  *  bump @babel/plugin-transform-runtime (#889) (6463f0d2)
  *  bump @testing-library/dom from 8.17.1 to 9.0.1 (eadcd2ee)
  *  bump eslint and @types/eslint (0dafda0d)
  *  bump style-loader from 3.3.1 to 3.3.2 (#891) (eb2e9489)
  *  bump webpack-dev-server from 4.10.0 to 4.13.1 (#890) (7c7cee55)
  *  bump jest-environment-jsdom from 29.3.1 to 29.5.0 (#888) (387e5066)
  *  bump @octokit/rest from 19.0.5 to 19.0.7 (#887) (5762b6b5)
  *  bump @babel/plugin-transform-react-jsx-source (#885) (9270675a)
  *  bump eslint-config-prettier from 8.5.0 to 8.7.0 (#884) (0155476e)
  *  bump jest from 29.3.1 to 29.5.0 (#867) (1f9e6401)
  *  bump @babel/plugin-transform-typescript (#881) (8c61184e)
  *  bump eslint-plugin-react from 7.31.1 to 7.32.2 (#880) (222edb2b)
  *  bump npmlog from 6.0.2 to 7.0.1 (269bedd8)
  *  bump terser-webpack-plugin from 5.3.6 to 5.3.7 (#878) (cc59a540)
  *  bump @typescript-eslint/parser from 5.35.1 to 5.55.0 (#876) (71d3dfd3)
  *  bump prettier from 2.8.3 to 2.8.4 (#871) (647b257c)
  *  bump simple-git from 3.13.0 to 3.17.0 (#875) (9d438125)
  *  bump @types/react-dom from 18.0.6 to 18.0.11 (#874) (84e5dd80)
  *  bump @types/unused-files-webpack-plugin (#873) (22d04c82)
  *  bump @prettier/plugin-php from 0.19.3 to 0.19.4 (#868) (6ccc0747)
  *  bump webpack from 5.75.0 to 5.76.2 (#863) (41efbfef)
  *  bump @typescript-eslint/eslint-plugin (#866) (90e32a0f)
  *  bump babel-jest from 29.3.1 to 29.5.0 (#865) (56b1c219)
  *  bump @babel/preset-typescript from 7.18.6 to 7.21.0 (#864) (7780bfaf)
  *  bump lint-staged from 13.1.0 to 13.2.0 (#862) (d57f943b)
  *  bump typescript from 4.7.4 to 4.9.5 (#861) (73a8ed61)
* **change-log:**  v2.1.7 (#854) (4e993008)

##### New Features

* **one-click:**  configure appID and webhook (#914) (771327a9)
* **auth:**  remove headers of webhook (#903) (726f05ec)
* **link:**  settings tab into woocommerce (#912) (14a33339)
* **clean:**
  *  remove unused php code (f3c54a05)
  *  more (#857) (55d6ab8e)
  *  clean (#856) (23f021c1)
* **update:**
  *  update all (ad52969c)
  *  update all (8169f05c)
* **codeowners:**  add (#892) (fe7caecb)
* **assets:**  improve (#882) (f16a9a80)
* **security:**  add public key signature validation (#860) (62df4b5b)
* **version:**  v2.1.8 (#858) (d94106f4)
* **release:**  release v2.1.8 (#855) (9462e4a9)

##### Bug Fixes

* **config:**  staging (#883) (beb8fc87)
* **config-version:**  fix the config and the version (#859) (63336b0f)

#### 2.1.7 (2023-03-14)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @babel/core and @types/babel__core (#852) (18cb33e5)
  *  bump @types/uuid from 8.3.4 to 9.0.1 (#836) (94380d63)
  *  bump regenerator-runtime from 0.13.9 to 0.13.11 (#819) (ad99b810)
  *  bump eslint-plugin-compat from 4.0.2 to 4.1.2 (#839) (a608bdb7)
  *  bump @prettier/plugin-php from 0.19.2 to 0.19.3 (#842) (1f2f657c)
  *  bump @types/react from 18.0.17 to 18.0.28 (#843) (7d28092e)
  *  bump @babel/cli from 7.18.10 to 7.21.0 (#845) (41618324)
* **deps:**
  *  bump koa from 2.13.4 to 2.14.1 (#844) (f11c4cd3)
  *  bump libphonenumber-js from 1.10.13 to 1.10.21 (#846) (75108d2e)
  *  bump styled-components from 5.3.5 to 5.3.9 (#849) (5cb3134a)
* **change-log:**  v2.1.6 (#850) (bc38f6fc)

##### Bug Fixes

* **changelog:**  update (#853) (93c5a3cc)

#### 2.1.6 (2023-03-13)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint-plugin-jsx-a11y from 6.6.1 to 6.7.1 (#820) (e152c372)
  *  bump terser-webpack-plugin from 5.3.5 to 5.3.6 (#821) (584d0871)
  *  bump css-loader from 6.7.1 to 6.7.3 (#823) (cc364b12)
  *  bump husky from 8.0.1 to 8.0.3 (#825) (8d9625c5)
  *  bump @types/styled-system from 5.1.15 to 5.1.16 (#826) (14a4cba3)
  *  bump @babel/plugin-proposal-optional-chaining (#833) (54ada80a)
  *  bump @typescript-eslint/eslint-plugin (#834) (25fe0a18)
  *  bump @babel/preset-env from 7.18.10 to 7.20.2 (03b6756b)
  *  bump @prettier/plugin-php from 0.18.9 to 0.19.2 (5092500b)
  *  bump webpack from 5.74.0 to 5.75.0 (#809) (138bf299)
  *  bump prettier and @types/prettier (#811) (a04a5294)
  *  bump @babel/plugin-transform-typescript (#813) (3881ae5f)
  *  bump eslint-plugin-import from 2.26.0 to 2.27.5 (#814) (e333b992)
  *  bump @pmmmwh/react-refresh-webpack-plugin (#816) (1bf1d46b)
  *  bump babel-loader from 8.2.5 to 9.1.2 (#817) (79e67ebb)
  *  bump esbuild-register from 3.3.3 to 3.4.2 (#818) (6c1edd9f)
  *  bump jest from 28.1.3 to 29.3.1 (7f5fd72d)
  *  bump eslint and @types/eslint (3b472647)
  *  bump dotenv-webpack from 7.1.1 to 8.0.1 (#728) (86d1e6c4)
  *  bump @octokit/rest from 18.12.0 to 19.0.5 (#774) (7fb0256e)
  *  bump eslint-plugin-no-only-tests from 2.6.0 to 3.1.0 (#776) (b4bbf2a6)
  *  bump babel-jest from 28.1.3 to 29.3.1 (#793) (8a508c91)
  *  bump jest-environment-jsdom from 28.1.3 to 29.3.1 (#794) (469f6629)
  *  bump eslint-import-resolver-typescript (#805) (82049839)
* **deps:**
  *  bump jquery and @types/jquery (#812) (b19ec474)
  *  bump vite from 2.9.14 to 4.0.4 (#804) (469ffeb2)
* **change-log:**  v2.1.4 (#785) (d49ec371)

##### Chores

* **version:**  update readme.txt (#786) (2c9c2b69)

##### New Features

* **endpoint:**  update endpoint (d0cc49f5)
* **release:**  v2.1.5 (#837) (72590844)
* **readme:**  new readme (#835) (b4b2c457)
* **bump:**  bump (8922771a)

##### Bug Fixes

* **error:**  fix error handling for lovtok, fix entria/woovi#41526 (ba664062)

#### 2.1.4 (2022-10-25)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/eslint-plugin (#743) (57534bf3)
  *  bump eslint-plugin-react from 7.31.0 to 7.31.1 (#747) (c94781ef)
  *  bump @typescript-eslint/parser from 5.34.0 to 5.35.1 (#742) (2a4ec673)
  *  bump eslint-plugin-react from 7.30.1 to 7.31.0 (#741) (46c42f60)
  *  bump @typescript-eslint/eslint-plugin (#735) (c16d37e1)
  *  bump @babel/core from 7.18.10 to 7.18.13 (#739) (16b185aa)
  *  bump simple-git from 3.12.0 to 3.13.0 (#737) (3aa5970e)
  *  bump @typescript-eslint/parser from 5.33.1 to 5.34.0 (#736) (d44c05ba)
  *  bump terser-webpack-plugin from 5.3.4 to 5.3.5 (#731) (209c382b)
  *  bump @typescript-eslint/eslint-plugin (#729) (285d3332)
  *  bump @typescript-eslint/parser from 5.33.0 to 5.33.1 (#726) (2da88aaf)
  *  bump terser-webpack-plugin from 5.3.3 to 5.3.4 (#725) (e3ceff9c)
  *  bump @types/styled-components from 5.1.25 to 5.1.26 (#724) (6c66fdcb)
  *  bump @typescript-eslint/parser from 5.32.0 to 5.33.0 (#716) (52613dfa)
  *  bump webpack-dev-server from 4.9.3 to 4.10.0 (#719) (d1fac4f6)
  *  bump @testing-library/user-event from 14.4.2 to 14.4.3 (#720) (331e3f2c)
  *  bump @testing-library/dom from 8.16.1 to 8.17.1 (#717) (b4d70e76)
  *  bump @typescript-eslint/eslint-plugin (#715) (cc3d2e20)
  *  bump simple-git from 3.11.0 to 3.12.0 (#714) (1e1b79f4)
  *  bump @types/react from 18.0.16 to 18.0.17 (#713) (c40e7a2c)
  *  bump @testing-library/dom from 8.16.0 to 8.16.1 (#708) (af0b51e3)
  *  bump @testing-library/user-event from 14.4.1 to 14.4.2 (#712) (a06dda7f)
  *  bump @types/react from 18.0.15 to 18.0.16 (#711) (4532af72)
  *  bump @types/prettier from 2.6.4 to 2.7.0 (#710) (78e507f7)
  *  bump @babel/plugin-transform-typescript (#709) (a1f25711)
  *  bump @testing-library/jest-dom from 5.16.4 to 5.16.5 (#707) (32f234f8)
  *  bump @testing-library/user-event from 14.3.0 to 14.4.1 (#706) (a3f18212)
  *  bump @babel/plugin-transform-runtime (#705) (64b260dd)
  *  bump @babel/preset-env from 7.18.9 to 7.18.10 (#703) (3490f2bd)
  *  bump @typescript-eslint/parser from 5.31.0 to 5.32.0 (#704) (4812bfe3)
  *  bump @babel/cli from 7.18.9 to 7.18.10 (#699) (2b6c8358)
  *  bump @typescript-eslint/eslint-plugin (#702) (67d09e9f)
  *  bump @babel/core from 7.18.9 to 7.18.10 (#701) (65c46043)
  *  bump @babel/plugin-transform-typescript (#698) (f1547b0b)
  *  bump @babel/plugin-proposal-export-default-from (#696) (c3d9d4ad)
  *  bump simple-git from 3.10.0 to 3.11.0 (#694) (03dcb572)
  *  bump @typescript-eslint/eslint-plugin (#689) (a7c90806)
  *  bump @types/prettier from 2.6.3 to 2.6.4 (#690) (afa496f5)
  *  bump @typescript-eslint/parser from 5.30.7 to 5.31.0 (#687) (8ab1fd8f)
  *  bump webpack from 5.73.0 to 5.74.0 (#688) (6152d6fb)
  *  bump @testing-library/user-event from 14.2.6 to 14.3.0 (#681) (c78867d3)
  *  bump eslint-plugin-jsx-a11y from 6.6.0 to 6.6.1 (#680) (bce40d75)
  *  bump @typescript-eslint/parser from 5.30.6 to 5.30.7 (#679) (341a6e12)
  *  bump @testing-library/user-event from 14.2.5 to 14.2.6 (#678) (bfbc0108)
  *  bump @babel/preset-env from 7.18.6 to 7.18.9 (#671) (e58327be)
  *  bump @babel/plugin-proposal-export-default-from (#673) (b38c82eb)
  *  bump @babel/core from 7.18.6 to 7.18.9 (#677) (8cbcebbc)
  *  bump @babel/plugin-proposal-optional-chaining (#670) (42170a09)
  *  bump @typescript-eslint/eslint-plugin (#676) (794eb5e0)
  *  bump @babel/plugin-transform-runtime (#672) (4e6818a8)
  *  bump @babel/plugin-proposal-export-namespace-from (#669) (992acff1)
  *  bump @babel/cli from 7.18.6 to 7.18.9 (#668) (7573b9f4)
  *  bump jest-environment-jsdom from 28.1.2 to 28.1.3 (#666) (45ff4f5d)
  *  bump babel-jest from 28.1.2 to 28.1.3 (#667) (244646cc)
  *  bump @types/koa from 2.13.4 to 2.13.5 (#665) (37e43f21)
  *  bump @testing-library/user-event from 14.2.1 to 14.2.5 (#662) (24f645db)
  *  bump jest from 28.1.2 to 28.1.3 (#661) (856b27b3)
  *  bump @typescript-eslint/parser from 5.30.5 to 5.30.6 (#657) (77a4d997)
  *  bump @testing-library/dom from 8.15.0 to 8.16.0 (#658) (e14464d3)
  *  bump @typescript-eslint/eslint-plugin (#656) (4605ca68)
  *  bump @types/react from 18.0.14 to 18.0.15 (#654) (57231144)
  *  bump @types/react-dom from 18.0.5 to 18.0.6 (#655) (386a3eb1)
  *  bump @testing-library/dom from 8.14.0 to 8.15.0 (#652) (9b8281cd)
  *  bump @babel/plugin-transform-typescript (#651) (bcfc0415)
  *  bump moment from 2.29.3 to 2.29.4 (#646) (d2d19da5)
  *  bump babel-jest from 28.1.1 to 28.1.2 (#630) (bd1e1d38)
  *  bump @typescript-eslint/eslint-plugin (#644) (963236a0)
  *  bump @typescript-eslint/parser from 5.30.4 to 5.30.5 (#643) (d844916d)
  *  bump @babel/preset-env from 7.18.2 to 7.18.6 (#624) (48e63f64)
  *  bump @babel/plugin-proposal-export-namespace-from (#641) (d57bc046)
  *  bump @babel/preset-typescript from 7.17.12 to 7.18.6 (#617) (e6c6da31)
  *  bump @babel/plugin-proposal-export-default-from (#642) (f2e9020d)
  *  bump dotenv-webpack from 7.1.0 to 7.1.1 (#640) (39ee2015)
  *  bump @babel/plugin-transform-react-jsx-source (#636) (757a1163)
  *  bump @prettier/plugin-php from 0.18.8 to 0.18.9 (#635) (e73b773f)
  *  bump jest-environment-jsdom from 28.1.1 to 28.1.2 (#638) (c1ed2455)
  *  bump @babel/preset-react from 7.17.12 to 7.18.6 (#637) (84bea171)
  *  bump @typescript-eslint/eslint-plugin (#633) (c7cd73cd)
  *  bump webpack-dev-server from 4.9.2 to 4.9.3 (#629) (486c70c7)
  *  bump @babel/plugin-proposal-class-properties (#614) (5caffa7c)
  *  bump @babel/plugin-transform-typescript (#631) (592b00c1)
  *  bump @babel/plugin-proposal-optional-chaining (#618) (c9e85c37)
  *  bump @babel/cli from 7.17.10 to 7.18.6 (#620) (37d840d8)
  *  bump eslint-plugin-react from 7.30.0 to 7.30.1 (#621) (2c05d4a4)
  *  bump @babel/plugin-transform-runtime (#628) (ed28eeb9)
  *  bump simple-git from 3.9.0 to 3.10.0 (#627) (6d7b94ed)
  *  bump @typescript-eslint/parser from 5.29.0 to 5.30.4 (#625) (6e6a5c01)
  *  bump @babel/plugin-proposal-nullish-coalescing-operator (#622) (23829dd9)
  *  bump eslint-plugin-jsx-a11y from 6.5.1 to 6.6.0 (#623) (fd49841e)
  *  bump eslint-plugin-prettier from 4.0.0 to 4.2.1 (#616) (1d5367b3)
  *  bump jest from 28.1.1 to 28.1.2 (#615) (1ebca903)
  *  bump @babel/core from 7.18.5 to 7.18.6 (#613) (e68ee1a8)
  *  bump @typescript-eslint/eslint-plugin (#607) (7d29c880)
  *  bump @typescript-eslint/parser from 5.28.0 to 5.29.0 (#611) (7a86eb99)
  *  bump simple-git from 3.8.0 to 3.9.0 (#610) (073477ad)
  *  bump @testing-library/dom from 8.13.0 to 8.14.0 (#606) (30906c2e)
  *  bump @types/testing-library__jest-dom (#605) (3578c7c3)
  *  bump simple-git from 3.7.1 to 3.8.0 (#604) (658d4b4e)
  *  bump @types/react from 18.0.12 to 18.0.14 (#599) (2b4ef6db)
  *  bump typescript from 4.7.3 to 4.7.4 (#602) (6ccfcf67)
  *  bump prettier from 2.7.0 to 2.7.1 (#601) (e7b56e53)
  *  bump @testing-library/user-event from 14.2.0 to 14.2.1 (#598) (d0fe78a7)
  *  bump eslint from 8.17.0 to 8.18.0 (#597) (b25bbb2b)
  *  bump @types/testing-library__jest-dom (#596) (a0601786)
  *  bump prettier from 2.6.2 to 2.7.0 (#593) (14f34ab4)
  *  bump react-refresh from 0.13.0 to 0.14.0 (#594) (b5b5ff3a)
  *  bump eslint-plugin-react-hooks from 4.5.0 to 4.6.0 (#591) (fa1400ad)
  *  bump @typescript-eslint/eslint-plugin (#587) (584b5b38)
  *  bump @babel/core from 7.18.2 to 7.18.5 (#588) (cf72eea2)
  *  bump @typescript-eslint/parser from 5.27.1 to 5.28.0 (#586) (9b595414)
  *  bump webpack-cli from 4.9.2 to 4.10.0 (#584) (d6f60b83)
  *  bump @prettier/plugin-php from 0.18.7 to 0.18.8 (#585) (abb0f479)
  *  bump @webpack-cli/serve from 1.6.1 to 1.7.0 (#582) (6d68ab6b)
  *  bump jest from 28.1.0 to 28.1.1 (#581) (8c32c72d)
  *  bump @types/eslint from 8.4.2 to 8.4.3 (#580) (b883cc14)
  *  bump jest-environment-jsdom from 28.1.0 to 28.1.1 (#578) (c7cd7839)
  *  bump babel-jest from 28.1.0 to 28.1.1 (#577) (dfa48913)
* **deps:**
  *  bump jquery from 3.6.0 to 3.6.1 (#744) (8133423d)
  *  bump core-js from 3.24.1 to 3.25.0 (#740) (d6b3ec0b)
  *  bump libphonenumber-js from 1.10.12 to 1.10.13 (#733) (b7cb11d5)
  *  bump libphonenumber-js from 1.10.11 to 1.10.12 (#723) (86250b96)
  *  bump core-js from 3.24.0 to 3.24.1 (#693) (8f73e3df)
  *  bump libphonenumber-js from 1.10.10 to 1.10.11 (#692) (0edab9c2)
  *  bump libphonenumber-js from 1.10.9 to 1.10.10 (#691) (cb302402)
  *  bump core-js from 3.23.5 to 3.24.0 (#686) (670334ad)
  *  bump libphonenumber-js from 1.10.8 to 1.10.9 (#684) (6307d444)
  *  bump libphonenumber-js from 1.10.7 to 1.10.8 (#675) (44018152)
  *  bump core-js from 3.23.4 to 3.23.5 (#664) (bbf2d591)
  *  bump vite from 2.9.13 to 2.9.14 (#653) (0dc98338)
  *  bump core-js from 3.23.3 to 3.23.4 (#648) (ed76f60d)
  *  bump qrcode.react from 3.0.2 to 3.1.0 (#639) (770e0c7a)
  *  bump core-js from 3.23.2 to 3.23.3 (#632) (531b7d51)
  *  bump vite from 2.9.12 to 2.9.13 (#612) (bd5277c8)
  *  bump core-js from 3.23.1 to 3.23.2 (#609) (1d2690c8)
  *  bump libphonenumber-js from 1.10.6 to 1.10.7 (#608) (835be127)
  *  bump react-dom from 18.1.0 to 18.2.0 (#603) (a0a4dbf4)
  *  bump react from 18.1.0 to 18.2.0 (#595) (30aa70a9)
  *  bump core-js from 3.23.0 to 3.23.1 (#592) (b5b4faa6)
  *  bump core-js from 3.22.8 to 3.23.0 (#589) (b3788f91)
  *  bump vite from 2.9.10 to 2.9.12 (#583) (6d30bdfe)

##### Chores

* **version:**  upgrade to 2.1.4 (#784) (33e97491)

##### New Features

* **api:**
  *  avoid i18n (7f6c724a)
  *  show error returned from api (f38670ec)

#### 2.1.3 (2022-06-08)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/parser from 5.27.0 to 5.27.1 (#574) (ebad06af)
  *  bump webpack-dev-server from 4.9.1 to 4.9.2 (#572) (9be46fdc)
  *  bump @typescript-eslint/eslint-plugin (#571) (a00bb51a)
  *  bump esbuild-register from 3.3.2 to 3.3.3 (#568) (f8484060)
  *  bump @types/react from 18.0.9 to 18.0.12 (#570) (89d1adaf)
  *  bump typescript from 4.7.2 to 4.7.3 (#569) (52164426)
  *  bump eslint from 8.16.0 to 8.17.0 (#567) (47d49e8a)
  *  bump webpack from 5.72.1 to 5.73.0 (#566) (740c0fd0)
  *  bump terser-webpack-plugin from 5.3.2 to 5.3.3 (#565) (ef17cbf7)
  *  bump webpack-dev-server from 4.9.0 to 4.9.1 (#564) (4a7c370a)
  *  bump terser-webpack-plugin from 5.3.1 to 5.3.2 (#560) (72a7e387)
  *  bump @typescript-eslint/eslint-plugin (#558) (cfe9860a)
  *  bump @testing-library/react from 13.2.0 to 13.3.0 (#554) (46f8afe6)
  *  bump @prettier/plugin-php from 0.18.6 to 0.18.7 (#559) (313a3ba4)
  *  bump lint-staged from 12.4.2 to 12.4.3 (#556) (847253a6)
  *  bump @typescript-eslint/parser from 5.26.0 to 5.27.0 (#557) (ac298cf2)
  *  bump @types/prettier from 2.6.1 to 2.6.3 (#555) (a2a084b1)
  *  bump @babel/plugin-transform-typescript (#553) (b80bbd16)
  *  bump lint-staged from 12.4.1 to 12.4.2 (#551) (5e9414d1)
  *  bump @babel/preset-env from 7.18.0 to 7.18.2 (#549) (63be6523)
  *  bump @babel/core from 7.18.0 to 7.18.2 (#548) (52e2a248)
  *  bump @babel/plugin-transform-runtime (#547) (bd8c633a)
  *  bump @prettier/plugin-php from 0.18.5 to 0.18.6 (#546) (ad9ee249)
  *  bump typescript from 4.6.4 to 4.7.2 (#544) (5220eae4)
  *  bump husky from 7.0.4 to 8.0.1 (6c16af7b)
* **deps:**
  *  bump vite from 2.9.9 to 2.9.10 (#573) (5e56b1bd)
  *  bump core-js from 3.22.7 to 3.22.8 (#561) (53296a4a)
  *  bump core-js from 3.22.6 to 3.22.7 (#550) (1cde666d)
  *  bump libphonenumber-js from 1.10.5 to 1.10.6 (#545) (f5baadcf)
* **change-log:**  v2.1.2 (#540) (b93aefc5)

##### Chores

* **register:**  fix link tags (42dc6f01)
* **changelog:**  add the changes of 2.1.2 (#541) (d5a6a3be)

##### New Features

* **description:**  improve description (#552) (286faf29)

##### Bug Fixes

* **stable:**  fix stable release (38f4ea57)

#### 2.1.2 (2022-05-24)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/eslint-plugin (#539) (2cc7dfe2)
  *  bump @typescript-eslint/parser from 5.25.0 to 5.26.0 (#536) (47c27537)
  *  bump @prettier/plugin-php from 0.18.4 to 0.18.5 (#535) (877db267)
  *  bump @types/react-dom from 18.0.4 to 18.0.5 (#537) (adc8ceef)
  *  bump @babel/plugin-proposal-class-properties (#522) (67ce6596)
  *  bump @babel/preset-typescript from 7.16.7 to 7.17.12 (#531) (64f59ee8)
  *  bump @babel/plugin-transform-runtime (#529) (f3f21e76)
  *  bump @babel/plugin-proposal-export-namespace-from (#532) (e51258b1)
  *  bump @babel/preset-env from 7.17.10 to 7.18.0 (#520) (bec5c54a)
  *  bump @typescript-eslint/eslint-plugin (#530) (a9388139)
  *  bump eslint-plugin-react-hooks from 4.4.0 to 4.5.0 (#473) (28e7b12c)
  *  bump @babel/plugin-transform-typescript (#517) (c1395045)
  *  bump eslint from 8.15.0 to 8.16.0 (#521) (7a6635d3)
  *  bump @babel/plugin-proposal-nullish-coalescing-operator (#519) (0be41c13)
  *  bump @babel/preset-react from 7.16.7 to 7.17.12 (#528) (2872a720)
  *  bump eslint-plugin-react from 7.29.4 to 7.30.0 (#527) (7a9b28df)
  *  bump @pmmmwh/react-refresh-webpack-plugin (#525) (2d77a7b4)
  *  bump @typescript-eslint/parser from 5.23.0 to 5.25.0 (#524) (31c6c5e2)
  *  bump @babel/core from 7.17.10 to 7.18.0 (#523) (d0c441b7)
  *  bump @babel/plugin-proposal-optional-chaining (#515) (3c60705b)
  *  bump @babel/plugin-proposal-export-default-from (#516) (703ab942)
  *  bump @types/prettier from 2.6.0 to 2.6.1 (#513) (cfca10e7)
  *  bump @types/react-dom from 18.0.3 to 18.0.4 (#510) (f2362ee3)
  *  bump @testing-library/user-event from 14.1.1 to 14.2.0 (#511) (da512b7d)
  *  bump webpack from 5.72.0 to 5.72.1 (#507) (250a2956)
  *  bump @pmmmwh/react-refresh-webpack-plugin (#506) (ad959984)
  *  bump @typescript-eslint/eslint-plugin (#504) (54df007b)
  *  bump @typescript-eslint/parser from 5.22.0 to 5.23.0 (#505) (d5812dba)
  *  bump jest from 28.0.3 to 28.1.0 (#499) (ad760bc7)
  *  bump jest-environment-jsdom from 28.0.2 to 28.1.0 (#501) (ee152d46)
  *  bump eslint from 8.14.0 to 8.15.0 (#502) (c4cfbbec)
  *  bump @types/react from 18.0.8 to 18.0.9 (#500) (0df21a0f)
  *  bump babel-jest from 28.0.3 to 28.1.0 (#497) (f5f31257)
  *  bump @testing-library/react from 13.1.1 to 13.2.0 (#495) (9563b58e)
  *  bump webpack-dev-server from 4.8.1 to 4.9.0 (#492) (1c29f0ac)
  *  bump @types/eslint from 8.4.1 to 8.4.2 (#494) (2caec5f4)
  *  bump @typescript-eslint/parser from 5.21.0 to 5.22.0 (#491) (f09c9b97)
  *  bump @typescript-eslint/eslint-plugin (#490) (23fba2bb)
  *  bump babel-jest from 28.0.1 to 28.0.3 (#489) (6d7fd491)
  *  bump typescript from 4.6.3 to 4.6.4 (#482) (d887abc2)
  *  bump jest from 28.0.1 to 28.0.3 (#484) (596c9edc)
  *  bump @babel/preset-env from 7.16.11 to 7.17.10 (#479) (29e6eab1)
  *  bump @types/react from 18.0.7 to 18.0.8 (#485) (430b62d2)
  *  bump @babel/cli from 7.17.6 to 7.17.10 (#477) (bd56028c)
  *  bump lint-staged from 12.4.0 to 12.4.1 (#483) (0bc220c5)
  *  bump @babel/plugin-transform-runtime (#480) (8165870b)
  *  bump @types/react-dom from 18.0.2 to 18.0.3 (#478) (513c4797)
  *  bump react-refresh from 0.12.0 to 0.13.0 (#474) (3df8fd6a)
  *  bump jest-environment-jsdom from 28.0.1 to 28.0.2 (#472) (331f2ecd)
  *  bump @babel/core from 7.17.9 to 7.17.10 (#471) (646b8262)
  *  bump babel-jest from 27.5.1 to 28.0.0 (8613547c)
  *  bump @typescript-eslint/eslint-plugin (#466) (a40131ec)
  *  bump @types/react from 18.0.6 to 18.0.7 (#464) (a50b4f72)
  *  bump @typescript-eslint/parser from 5.20.0 to 5.21.0 (#463) (1cc603b2)
  *  bump simple-git from 3.7.0 to 3.7.1 (#462) (11a7e533)
  *  bump eslint from 8.13.0 to 8.14.0 (#461) (a7ce9ff7)
  *  bump @types/react from 18.0.5 to 18.0.6 (#459) (68566985)
  *  bump @types/react-dom from 18.0.1 to 18.0.2 (#458) (7ed93689)
  *  bump npmlog from 6.0.1 to 6.0.2 (#455) (1415996a)
  *  bump babel-loader from 8.2.4 to 8.2.5 (#454) (97603a6e)
  *  bump simple-git from 3.6.0 to 3.7.0 (#452) (6f61e98b)
  *  bump lint-staged from 12.3.8 to 12.4.0 (#453) (a7e2ba8f)
  *  bump @typescript-eslint/eslint-plugin (#451) (d14eacfc)
  *  bump @typescript-eslint/parser from 5.19.0 to 5.20.0 (#450) (53620b57)
  *  bump @testing-library/user-event from 14.1.0 to 14.1.1 (#446) (765aec83)
  *  bump lint-staged from 12.3.7 to 12.3.8 (#448) (3c5fa854)
  *  bump moment from 2.29.2 to 2.29.3 (#447) (58dcf203)
  *  bump @testing-library/react from 13.0.1 to 13.1.1 (#445) (0e429b34)
  *  bump @types/react-dom from 18.0.0 to 18.0.1 (#442) (87e6eb96)
  *  bump @types/react from 18.0.4 to 18.0.5 (#443) (382466e7)
  *  bump @types/react from 18.0.3 to 18.0.4 (#440) (0783b943)
  *  bump semver from 7.3.6 to 7.3.7 (#438) (670bcca1)
  *  bump @types/react from 18.0.2 to 18.0.3 (#439) (12394244)
  *  bump @types/react from 17.0.43 to 18.0.2 (2e3732d8)
  *  bump @types/react-dom from 17.0.14 to 18.0.0 (6cfeae18)
  *  bump @testing-library/react from 13.0.0 to 13.0.1 (#436) (dd979759)
  *  bump webpack from 5.71.0 to 5.72.0 (#428) (ddb6e895)
  *  bump @typescript-eslint/eslint-plugin (#431) (8848cdbb)
  *  bump eslint from 8.12.0 to 8.13.0 (#427) (d6f81869)
  *  bump @types/prettier from 2.4.4 to 2.6.0 (#435) (72a6362a)
  *  bump @types/styled-components from 5.1.24 to 5.1.25 (#432) (e8f7d04c)
  *  bump simple-git from 3.5.0 to 3.6.0 (#429) (2dcf02f8)
  *  bump @testing-library/user-event from 14.0.4 to 14.1.0 (#430) (5b072227)
  *  bump @typescript-eslint/parser from 5.18.0 to 5.19.0 (#426) (5fec3feb)
  *  bump @testing-library/jest-dom from 5.16.3 to 5.16.4 (#421) (1f76d8b1)
  *  bump eslint-plugin-import from 2.25.4 to 2.26.0 (#423) (a6faeba9)
  *  bump @babel/core from 7.17.8 to 7.17.9 (#424) (fa1e1825)
  *  bump webpack-dev-server from 4.7.4 to 4.8.1 (#422) (2467727c)
  *  bump semver from 7.3.5 to 7.3.6 (#420) (c7963992)
  *  bump @testing-library/dom from 8.12.0 to 8.13.0 (#419) (b9384037)
  *  bump webpack from 5.70.0 to 5.71.0 (#415) (2e3513c8)
  *  bump moment from 2.29.1 to 2.29.2 (#412) (e7f63978)
  *  bump @typescript-eslint/parser from 5.17.0 to 5.18.0 (#417) (2ba5558f)
  *  bump @pmmmwh/react-refresh-webpack-plugin (#418) (ef9c3d59)
  *  bump @typescript-eslint/eslint-plugin (#411) (5ecfd918)
  *  bump @testing-library/user-event from 14.0.3 to 14.0.4 (#410) (61377f3f)
  *  bump eslint-import-resolver-typescript (60e025b2)
  *  bump prettier from 2.6.1 to 2.6.2 (#409) (677402c2)
* **deps:**
  *  bump libphonenumber-js from 1.10.4 to 1.10.5 (#538) (1d6dfd4a)
  *  bump libphonenumber-js from 1.9.53 to 1.10.4 (#526) (0859b91a)
  *  bump core-js from 3.22.5 to 3.22.6 (#518) (75a49b29)
  *  bump qrcode.react from 3.0.1 to 3.0.2 (#512) (614c4999)
  *  bump vite from 2.9.8 to 2.9.9 (#509) (ddbdfa32)
  *  bump core-js from 3.22.4 to 3.22.5 (#508) (e67f00df)
  *  bump libphonenumber-js from 1.9.52 to 1.9.53 (#496) (a812cbc8)
  *  bump vite from 2.9.6 to 2.9.8 (#493) (ef5d4ebb)
  *  bump react-dom from 18.0.0 to 18.1.0 (#488) (6a57869f)
  *  bump core-js from 3.22.3 to 3.22.4 (#486) (f39fc907)
  *  bump react from 18.0.0 to 18.1.0 (#475) (b196323e)
  *  bump core-js from 3.22.2 to 3.22.3 (#481) (7cf1c469)
  *  bump vite from 2.9.5 to 2.9.6 (#476) (ef103ba9)
  *  bump libphonenumber-js from 1.9.51 to 1.9.52 (#460) (5a3e3c50)
  *  bump core-js from 3.22.1 to 3.22.2 (#457) (498b88a3)
  *  bump core-js from 3.22.0 to 3.22.1 (#456) (81ea81e4)
  *  bump core-js from 3.21.1 to 3.22.0 (#449) (5c5201d5)
  *  bump vite from 2.9.4 to 2.9.5 (#444) (aad43929)
  *  bump vite from 2.9.1 to 2.9.4 (#441) (1669ce55)
  *  bump libphonenumber-js from 1.9.50 to 1.9.51 (#425) (180d64b7)
  *  bump @material-ui/core from 4.12.3 to 4.12.4 (#414) (9af308e0)
  *  bump @material-ui/styles from 4.11.4 to 4.11.5 (#408) (159b9bf1)
  *  bump @material-ui/icons from 4.11.2 to 4.11.3 (#413) (fa893ef7)
* **change-log:**  v2.1.1 (#407) (d50286de)

##### New Features

* **edit-order:**  add payment-link on edit order page (#534) (a4c4c8ac)
* **my-order:**  add plugin on my-order page (#533) (51d17cb3)
* **dedupe:**  dedupe (7df99723)
* **update:**  update (eed441d2)

##### Bug Fixes

* **phone:**  send phone only if not is null the cellphone (#514) (3d2c0020)

#### 2.1.1 (2022-04-04)

##### New Features

* **blank-param:**  check os to run sed (#406) (3664bf15)
* **readme:**
  *  readme 2.1.1 (#405) (bb38c731)
  *  readme 2.1.0 (ceeddd20)
* **tests:**  try to add tests (e1466e27)
* **improve:**  improved logs (70d1d379)
* **split-plugins:**
  *  conditional zip (b26522ce)
  *  try to split the prod and staging (ffd15b17)

##### Bug Fixes

* **coupon:**  limit usage to 1 (99a1c8b5)
* **bug:**  do not decode a param, fix entria/woovi#31325 (712c2834)

#### 2.1.0 (2022-04-01)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @testing-library/react from 12.1.4 to 13.0.0 (a8616137)
  *  bump @testing-library/user-event from 14.0.0 to 14.0.3 (#398) (a831d88c)
  *  bump react-refresh from 0.11.0 to 0.12.0 (#393) (d5cc01ea)
  *  bump eslint-plugin-react-hooks from 4.3.0 to 4.4.0 (#388) (caefc100)
  *  bump react-refresh from 0.11.0 to 0.12.0 (#387) (62fd6286)
  *  bump simple-git from 3.4.0 to 3.5.0 (#386) (9d09d891)
  *  bump @testing-library/user-event from 13.5.0 to 14.0.0 (4741cccb)
  *  bump @typescript-eslint/eslint-plugin (#384) (dda28b2f)
  *  bump @typescript-eslint/parser from 5.16.0 to 5.17.0 (#383) (0594d5e9)
  *  bump @testing-library/jest-dom from 5.16.2 to 5.16.3 (#382) (e94086b7)
  *  bump @testing-library/dom from 8.11.4 to 8.12.0 (#380) (75408f29)
  *  bump @types/react from 17.0.42 to 17.0.43 (#381) (a60b614e)
  *  bump @prettier/plugin-php from 0.18.3 to 0.18.4 (#378) (228851fd)
  *  bump eslint from 8.11.0 to 8.12.0 (#376) (7c52a4c1)
  *  bump prettier from 2.6.0 to 2.6.1 (#375) (a5b108eb)
  *  bump typescript from 4.6.2 to 4.6.3 (#374) (1ae495c6)
  *  bump @testing-library/dom from 8.11.3 to 8.11.4 (#370) (9b0fbe85)
  *  bump babel-loader from 8.2.3 to 8.2.4 (#369) (f4057f4f)
  *  bump @types/react from 17.0.41 to 17.0.42 (#368) (2f178ae3)
  *  bump eslint-import-resolver-typescript (#367) (1e29e194)
  *  bump @typescript-eslint/eslint-plugin (#364) (189726f4)
  *  bump @typescript-eslint/parser from 5.15.0 to 5.16.0 (#363) (a238af68)
  *  bump @types/react-dom from 17.0.13 to 17.0.14 (#359) (df81c1fc)
  *  bump @babel/core from 7.17.7 to 7.17.8 (#361) (ad2b6ab2)
  *  bump @types/babel__core from 7.1.18 to 7.1.19 (#362) (86331731)
  *  bump lint-staged from 12.3.6 to 12.3.7 (#358) (17794b26)
  *  bump simple-git from 3.3.0 to 3.4.0 (#356) (3333f402)
  *  bump @types/react from 17.0.40 to 17.0.41 (#357) (3a749b8a)
  *  bump prettier from 2.5.1 to 2.6.0 (#352) (f4125533)
  *  bump lint-staged from 12.3.5 to 12.3.6 (#351) (ef610456)
  *  bump eslint-config-shellscape from 4.2.0 to 5.0.2 (b862f86c)
  *  bump @typescript-eslint/parser from 5.14.0 to 5.15.0 (#350) (8585e7bb)
  *  bump @typescript-eslint/eslint-plugin (#349) (ee65aeba)
  *  bump @babel/core from 7.17.5 to 7.17.7 (#348) (1cfef93a)
  *  bump eslint from 8.10.0 to 8.11.0 (#346) (d45ae53b)
  *  bump simple-git from 3.2.6 to 3.3.0 (#347) (b35b47d1)
  *  bump eslint-plugin-react from 7.29.3 to 7.29.4 (#345) (931917c1)
  *  bump @types/react from 17.0.39 to 17.0.40 (#344) (c4e447c8)
  *  bump @types/isomorphic-fetch from 0.0.35 to 0.0.36 (#343) (95538189)
  *  bump @testing-library/react from 12.1.3 to 12.1.4 (#342) (18e536b7)
  *  bump @prettier/plugin-php from 0.18.2 to 0.18.3 (#341) (439caa42)
  *  bump css-loader from 6.7.0 to 6.7.1 (#340) (52dc21e1)
  *  bump @typescript-eslint/eslint-plugin (#339) (31973218)
  *  bump @typescript-eslint/parser from 5.13.0 to 5.14.0 (#338) (ae75ff56)
  *  bump lint-staged from 12.3.4 to 12.3.5 (#336) (7ad66930)
  *  bump css-loader from 6.6.0 to 6.7.0 (#335) (c447875d)
  *  bump webpack from 5.69.1 to 5.70.0 (#334) (0203a9ce)
  *  bump eslint-plugin-react from 7.29.2 to 7.29.3 (#333) (3250419c)
  *  bump @types/react-dom from 17.0.12 to 17.0.13 (#331) (15438b8d)
  *  bump eslint-config-prettier from 8.4.0 to 8.5.0 (#330) (a248ff78)
  *  bump @types/styled-components from 5.1.23 to 5.1.24 (#328) (f3096600)
  *  bump @types/testing-library__jest-dom (#327) (08c9338e)
  *  bump @types/react-dom from 17.0.11 to 17.0.12 (#326) (ad7fc21e)
  *  bump @typescript-eslint/parser from 5.12.1 to 5.13.0 (#322) (9a3c0e79)
  *  bump typescript from 4.5.5 to 4.6.2 (#324) (64ac48e8)
  *  bump @typescript-eslint/eslint-plugin (#323) (3ed14e46)
  *  bump eslint from 8.9.0 to 8.10.0 (#321) (3613117b)
  *  bump eslint-plugin-react from 7.28.0 to 7.29.2 (#320) (ff0ad71a)
  *  bump @types/jquery from 3.5.13 to 3.5.14 (#319) (36832a87)
  *  bump @typescript-eslint/eslint-plugin (#317) (3dbed879)
  *  bump @babel/cli from 7.17.3 to 7.17.6 (#318) (af070ede)
  *  bump @typescript-eslint/parser from 5.12.0 to 5.12.1 (#316) (1ce65677)
  *  bump eslint-config-prettier from 8.3.0 to 8.4.0 (#314) (31035245)
  *  bump @prettier/plugin-php from 0.18.1 to 0.18.2 (#313) (49f53909)
* **deps:**
  *  bump vite from 2.9.0 to 2.9.1 (#396) (d704dfc6)
  *  bump qrcode.react from 3.0.0 to 3.0.1 (#394) (f3115c3f)
  *  bump qrcode.react from 2.0.0 to 3.0.0 (1d4281d2)
  *  bump styled-components from 5.3.3 to 5.3.5 (#377) (78fa3e07)
  *  bump libphonenumber-js from 1.9.49 to 1.9.50 (#360) (b421baaf)
  *  bump qrcode.react from 1.0.1 to 2.0.0 (ea70bbc3)
  *  bump vite from 2.8.5 to 2.8.6 (#329) (d2fa6425)
  *  bump vite from 2.8.4 to 2.8.5 (#325) (3ee90300)
  *  bump vite from 2.8.3 to 2.8.4 (#312) (0ffaf660)

##### New Features

* **giftbackAppliedValue:**
  *  validate if giftback is greater than zero (281331e7)
  *  use the new field to create the coupon (5232e4f1)
* **debug:**  improving debug (3bcd69e8)
* **coupon-name:**  rename to giftback (09b6a12f)
* **config:**  config (3dd8eb53)
* **woo:**  remove hijack (9ce13224)
* **coupon:**  use float and round instead int to calculate the coupon value (226814d4)
* **envs:**
  *  add the right env of plugin on stg (14786c41)
  *  kill hardcoded openpix_env (5f6ccc70)
  *  set prod as default (31b97246)
  *  improve how we managment our envs (fbeb45dc)
* **pack:**
  *  add name to see the name on zip files (a1e694ce)
  *  improve script to pack the files (ba125555)
* **readme:**  readme update (ca9b53b0)

##### Bug Fixes

* **refresh:**  fix refresh (0a3db361)
* **url:**  fix wrong usage of the plugins_url (695f8e94)
* **modal:**  close when paying as guest (6183fd8c)

#### 2.0.3 (2022-02-18)

##### Build System / Dependencies

* **deps-dev:**
  *  bump simple-git from 3.2.4 to 3.2.6 (#308) (072c070c)
  *  bump webpack from 5.69.0 to 5.69.1 (#307) (630ec0c7)
  *  bump @types/styled-components from 5.1.22 to 5.1.23 (#306) (eff58927)
  *  bump @babel/core from 7.17.4 to 7.17.5 (#305) (af59d73e)
  *  bump @babel/core from 7.17.2 to 7.17.4 (#298) (431592d6)
  *  bump @testing-library/react from 12.1.2 to 12.1.3 (#299) (795ccbe4)
  *  bump @babel/cli from 7.17.0 to 7.17.3 (#297) (26242312)
  *  bump webpack from 5.68.0 to 5.69.0 (#295) (3e05efe3)
* **deps:**
  *  bump core-js from 3.21.0 to 3.21.1 (#301) (658a9b9d)
  *  bump vite from 2.8.2 to 2.8.3 (#296) (eb8ed476)

##### New Features

* **changelog:**  changelog (8f17928b)
* **tests:**  more tests on checkout (2dabc943)
* **infra:**  test like end user (51af06e2)
* **warning:**  remove warning (38d7aa83)
* **giftback:**  remove warning to access the array data (140749e3)
* **svn:**  svn release (fbb49010)
* **readme:**  readme (a8d98da1)
* **main:**  main instead of master (d84167e7)

##### Bug Fixes

* **checkout:**  add event pay as a guest (cb30413e)

#### 2.0.2 (2022-02-15)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/parser from 5.11.0 to 5.12.0 (#288) (b7b5c972)
  *  bump @typescript-eslint/eslint-plugin (#287) (f0c016fd)
  *  bump @prettier/plugin-php from 0.18.0 to 0.18.1 (#282) (e4c51b67)
  *  bump lint-staged from 12.3.3 to 12.3.4 (#281) (3274d6eb)
  *  bump simple-git from 3.1.1 to 3.2.4 (#280) (ece3aad7)
  *  bump eslint from 8.8.0 to 8.9.0 (#279) (b7b86e18)
  *  bump npmlog from 6.0.0 to 6.0.1 (#275) (48746c17)
  *  bump @types/prettier from 2.4.3 to 2.4.4 (#274) (0c7c9ce2)
  *  bump babel-jest from 27.5.0 to 27.5.1 (#273) (f57fb435)
  *  bump jest from 27.5.0 to 27.5.1 (#272) (7851b425)
  *  bump @babel/core from 7.17.0 to 7.17.2 (#271) (704d5b7f)
  *  bump @typescript-eslint/eslint-plugin (#269) (6b1d1a23)
  *  bump @typescript-eslint/parser from 5.10.2 to 5.11.0 (#270) (ea8cd88b)
  *  bump jest from 27.4.7 to 27.5.0 (#268) (504570da)
  *  bump babel-jest from 27.4.6 to 27.5.0 (#266) (ee642231)
  *  bump @types/styled-components from 5.1.21 to 5.1.22 (#265) (3200fe0b)
  *  bump @prettier/plugin-php from 0.17.6 to 0.18.0 (#264) (731d119d)
  *  bump @types/react from 17.0.38 to 17.0.39 (#263) (6231f8a8)
  *  bump @babel/cli from 7.16.8 to 7.17.0 (#260) (928fc22c)
  *  bump @babel/core from 7.16.12 to 7.17.0 (#259) (0efe6736)
  *  bump @testing-library/jest-dom from 5.16.1 to 5.16.2 (#257) (23353cf5)
  *  bump @babel/plugin-transform-runtime (#258) (b80d3275)
  *  bump webpack-dev-server from 4.7.3 to 4.7.4 (#255) (4792a15f)
  *  bump css-loader from 6.5.1 to 6.6.0 (#256) (556ca78d)
  *  bump webpack-plugin-serve from 1.5.0 to 1.6.0 (#251) (d90525f8)
  *  bump lint-staged from 12.3.2 to 12.3.3 (#250) (4085ba0c)
  *  bump terser-webpack-plugin from 5.3.0 to 5.3.1 (#248) (357f3b48)
* **deps:**
  *  bump vite from 2.8.1 to 2.8.2 (#286) (b9a7519d)
  *  bump vite from 2.8.0 to 2.8.1 (#283) (65d47efc)
  *  bump libphonenumber-js from 1.9.48 to 1.9.49 (#278) (0e3cbdda)
  *  bump vite from 2.7.13 to 2.8.0 (#276) (1174c3a9)
  *  bump libphonenumber-js from 1.9.47 to 1.9.48 (#267) (a95e826b)
  *  bump core-js from 3.20.3 to 3.21.0 (#252) (9bcb812a)
  *  bump libphonenumber-js from 1.9.46 to 1.9.47 (#249) (9965126a)

##### New Features

* **update:**  update version using sed (3067e209)
* **checkout-plugin-mock-test:**  checkout test to validate openpix push call (#284) (f1ba2906)
* **rename-cashback-giftback:**  renaming to giftback (#277) (84679c00)
* **config:**  env local (90606b4a)

##### Bug Fixes

* **main:**  generate changelog using main (01e395b0)
* **customer:**  get customer from event complete (44c16166)
* **customer-by-shopper-taxid:**  fixing customer taxid field if shopper is logged in (#253) (b4187d9d)
* **tax-id:**  get taxid (57384479)

#### 2.0.1 (2022-02-01)

##### Build System / Dependencies

* **deps-dev:**
  *  bump @typescript-eslint/parser from 5.10.1 to 5.10.2 (#238) (2183180a)
  *  bump webpack from 5.67.0 to 5.68.0 (#240) (150adfe6)
  *  bump eslint-plugin-compat from 4.0.1 to 4.0.2 (#239) (abb975e2)
  *  bump @typescript-eslint/eslint-plugin (#237) (c1667197)

##### New Features

* **version:**  fix version (e4456bda)
* **pack:**  more stricti packing (78909262)
* **clean:**  cleanup (a84667b2)
* **cashback-complete-event:**  cashback complete event apply (#242) (450ba39c)
* **readonly:**  remove readonly fields (bf9ff84c)

##### Bug Fixes

* **pack:**  improve pack and add cashback includes (0fae416f)

## 2.0.0 (2022-01-31)

##### Build System / Dependencies

* **deps-dev:**
  *  bump eslint from 8.7.0 to 8.8.0 (#228) (23aad456)
  *  bump dotenv-webpack from 7.0.3 to 7.1.0 (#227) (ad7540cb)
  *  bump lint-staged from 12.3.1 to 12.3.2 (#223) (97b52152)
  *  bump simple-git from 3.1.0 to 3.1.1 (#221) (602cac8e)
  *  bump @testing-library/dom from 8.11.2 to 8.11.3 (#219) (acf6ea5e)
  *  bump @webpack-cli/serve from 1.6.0 to 1.6.1 (#216) (7d4d9706)
  *  bump @typescript-eslint/eslint-plugin (#214) (44de43f3)
  *  bump webpack-cli from 4.9.1 to 4.9.2 (#215) (52fa20a5)
  *  bump @typescript-eslint/parser from 5.10.0 to 5.10.1 (#213) (75e16a99)
  *  bump @types/eslint from 8.4.0 to 8.4.1 (#211) (dc87511c)
  *  bump webpack from 5.66.0 to 5.67.0 (#210) (1a6c93c2)
  *  bump @babel/core from 7.16.10 to 7.16.12 (#209) (985101f1)
  *  bump lint-staged from 12.2.2 to 12.3.1 (#207) (82856148)
  *  bump simple-git from 2.48.0 to 3.1.0 (715df2bc)
  *  bump @types/styled-components from 5.1.20 to 5.1.21 (#206) (55e84f24)
  *  bump @babel/preset-env from 7.16.10 to 7.16.11 (#205) (08df66cd)
  *  bump typescript from 4.5.4 to 4.5.5 (#204) (19964191)
  *  bump lint-staged from 12.2.1 to 12.2.2 (#203) (ab588ca5)
  *  bump @babel/preset-env from 7.16.8 to 7.16.10 (#200) (110d4549)
  *  bump @babel/core from 7.16.7 to 7.16.10 (#199) (74fabac2)
  *  bump @babel/plugin-transform-runtime (#198) (064e6d6e)
  *  bump @types/eslint from 8.2.2 to 8.4.0 (#197) (3f0fe461)
  *  bump lint-staged from 12.2.0 to 12.2.1 (#196) (7bc7372f)
  *  bump lint-staged from 12.1.7 to 12.2.0 (#194) (18eea494)
  *  bump @typescript-eslint/parser from 5.9.1 to 5.10.0 (#190) (0bbb0bc8)
  *  bump @typescript-eslint/eslint-plugin (#189) (4c09aaea)
  *  bump @testing-library/dom from 8.11.1 to 8.11.2 (#187) (2535a665)
  *  bump eslint from 8.6.0 to 8.7.0 (#185) (678d30c7)
  *  bump esbuild-register from 3.3.1 to 3.3.2 (#178) (35ef7136)
  *  bump webpack from 5.65.0 to 5.66.0 (#177) (52e817af)
  *  bump @types/prettier from 2.4.2 to 2.4.3 (#176) (812d7899)
  *  bump @types/styled-system from 5.1.14 to 5.1.15 (#173) (ed7177a8)
  *  bump webpack-dev-server from 4.7.2 to 4.7.3 (#175) (27148798)
  *  bump @types/jquery from 3.5.12 to 3.5.13 (#174) (38397a4a)
  *  bump @types/styled-components from 5.1.19 to 5.1.20 (#172) (bea8218f)
  *  bump @babel/preset-env from 7.16.7 to 7.16.8 (#171) (a49d1858)
  *  bump @babel/plugin-transform-runtime (#169) (78201e31)
  *  bump @typescript-eslint/parser from 5.9.0 to 5.9.1 (#168) (9dbfbf49)
  *  bump @types/jquery from 3.5.11 to 3.5.12 (#170) (2c26b7f0)
  *  bump @typescript-eslint/eslint-plugin (#166) (ca2114eb)
  *  bump @babel/plugin-transform-typescript (#165) (ae62e87c)
  *  bump @babel/cli from 7.16.7 to 7.16.8 (8e154442)
  *  bump lint-staged from 12.1.6 to 12.1.7 (#164) (2765c308)
  *  bump lint-staged from 12.1.5 to 12.1.6 (2ce03454)
  *  bump @types/eslint from 8.2.1 to 8.2.2 (#161) (3803ac15)
  *  bump eslint-plugin-compat from 4.0.0 to 4.0.1 (#160) (130128fa)
  *  bump @types/webpack-dev-server from 4.5.1 to 4.7.2 (#159) (61402c0e)
  *  bump jest from 27.4.6 to 27.4.7 (#158) (12af6d88)
  *  bump babel-jest from 27.4.5 to 27.4.6 (#157) (d7cc6bf8)
  *  bump jest from 27.4.5 to 27.4.6 (#156) (824fb79e)
  *  bump @typescript-eslint/eslint-plugin (#155) (14c6c820)
  *  bump @typescript-eslint/parser from 5.8.1 to 5.9.0 (#154) (18e6ab22)
  *  bump eslint from 8.5.0 to 8.6.0 (#153) (0487dac8)
  *  bump eslint-plugin-import from 2.25.3 to 2.25.4 (#151) (1baa0f5a)
  *  bump @types/babel__core from 7.1.17 to 7.1.18 (#150) (36459287)
  *  bump @types/webpack-dev-server from 4.5.0 to 4.5.1 (#149) (36c3b383)
  *  bump lint-staged from 12.1.4 to 12.1.5 (#148) (b496242f)
  *  bump @babel/preset-env from 7.16.5 to 7.16.7 (#145) (419d610e)
  *  bump @babel/plugin-proposal-export-namespace-from (#147) (ab41fd7f)
  *  bump @babel/plugin-proposal-optional-chaining (#142) (400d196e)
  *  bump @babel/plugin-proposal-export-default-from (#141) (05c1aa1f)
  *  bump @babel/core from 7.16.5 to 7.16.7 (#140) (b33f8c85)
  *  bump @babel/plugin-transform-react-jsx-source (#143) (bac89f28)
  *  bump @babel/preset-typescript from 7.16.5 to 7.16.7 (#144) (b24e975d)
  *  bump @babel/plugin-proposal-nullish-coalescing-operator (#135) (bdc5956e)
  *  bump @babel/preset-react from 7.16.5 to 7.16.7 (#138) (59421c9b)
  *  bump @babel/plugin-transform-runtime (#139) (10d57ed4)
  *  bump @babel/plugin-proposal-class-properties (#137) (6e888532)
  *  bump @babel/cli from 7.16.0 to 7.16.7 (#136) (64e69260)
  *  bump @babel/plugin-transform-typescript (#134) (f1c61bcd)
  *  bump webpack-dev-server from 4.7.1 to 4.7.2 (#133) (13d8f4d8)
  *  bump eslint-config-airbnb from 19.0.2 to 19.0.4 (#132) (afb8a2eb)
  *  bump @typescript-eslint/eslint-plugin (#128) (632ce5b2)
  *  bump @types/styled-components from 5.1.18 to 5.1.19 (#119) (ee6f0694)
  *  bump esbuild-register from 3.2.1 to 3.3.1 (#129) (bd2dba65)
  *  bump @typescript-eslint/parser from 5.8.0 to 5.8.1 (#127) (c92c4ef8)
  *  bump lint-staged from 12.1.3 to 12.1.4 (#125) (07c45a56)
  *  bump @types/styled-system from 5.1.13 to 5.1.14 (b1dec75b)
  *  bump @types/jquery from 3.5.10 to 3.5.11 (e5dabf23)
  *  bump @types/react from 17.0.37 to 17.0.38 (d79aa288)
  *  bump @types/webpack-plugin-serve from 1.4.1 to 1.4.2 (0192767e)
  *  bump @types/hard-source-webpack-plugin (fb7b40bc)
  *  bump @pmmmwh/react-refresh-webpack-plugin (32541e57)
  *  bump eslint-plugin-react from 7.27.1 to 7.28.0 (e3a47bce)
  *  bump webpack-dev-server from 4.6.0 to 4.7.1 (f59105c1)
* **deps:**
  *  bump libphonenumber-js from 1.9.44 to 1.9.46 (#222) (69fba5a4)
  *  bump vite from 2.7.12 to 2.7.13 (#195) (9a231f47)
  *  bump core-js from 3.20.2 to 3.20.3 (#186) (0f866719)
  *  bump vite from 2.7.10 to 2.7.12 (#184) (ad7cd769)
  *  bump core-js from 3.20.1 to 3.20.2 (#152) (f3d2dc11)
  *  bump vite from 2.7.9 to 2.7.10 (#146) (44f6331a)
  *  bump vite from 2.7.8 to 2.7.9 (#131) (fe871704)
  *  bump core-js from 3.20.0 to 3.20.1 (#130) (8b85c912)
  *  bump vite from 2.7.7 to 2.7.8 (#126) (83ed265f)
  *  bump vite from 2.7.4 to 2.7.7 (9004852c)

##### Chores

* **unused-code:**  remove commented code (f2b67aa9)

##### New Features

* **clean:**  cleanup old options (cab7ee14)
* **ignore:**  ignore production assets (d524f911)
* **prod:**
  *  improve prd release and wp (46eb2d57)
  *  rollback prod (c0ef146d)
* **checks:**  even more checks (a0024194)
* **strict:**  be more strict (d81bccb3)
* **test:**  simple test on checkout (4e90ca5f)
* **cashback-inactive-company:**  listen if cashback is inactive (#226) (7169e833)
* **growth:**
  *  reimplements growth cashback (f7ffe917)
  *  bring growth to pix plugin (ab374bf0)
* **unification-🤝:**  using only pay with pix plugin (#220) (273b4997)
* **unify:**  more unificatino (117c5775)
* **git:**  fix simple git (b2df5855)
* **get-customer-shopper:**  getting name, phone, email and taxid from shopper and adding to customer fields if not exists (#201) (4b258407)
* **cashback-coupon-apply:**  adding coupon on cashback checkout (#191) (e2b8e361)
* **cashback-detail-order-review:**  added cashback applied to order review (#188) (1eb21204)
* **cashback-apply:**
  *  removed unecessary print_r (41bb66d0)
  *  checkout (8c4fdc96)
  *  added cashback to a order (9419f68d)
* **main:**  main (86d09b1b)
* **cashback:**  more work on apply cashback (6e804e81)
* **update:**  update (36889b1d)
* **simplify:**  remove unused options (088d97f7)
* **inject:**  inject plugin js if beta flag is enabled (f48295cd)
* **plugin-js:**  inject js plugin on checkout (c8d647ce)
* **merchant-sale:**  see orders to apply cashback (cfd79b37)
* **orders:**
  *  create new plugin (30fda8fa)
  *  add order track (6a0a9443)
* **orderId:**  limit orderId on comment to maxlength 140 (ef1a4e29)
* **typo:**  typo (ed1dcce6)
* **install:**  installment instrumentsion plugin on readme (c15fc2fe)

##### Bug Fixes

* **click:**  use single click instead of two, fix entria/woovi#29536 (533e7177)
* **woocommerce-cashback-import:**  removing cashback import (#224) (628c0a9e)
* **import:**  remove import (57c4f808)
* **cashback-apply:**  avoid ui apply of cashback more than once (#192) (484bd604)
* **include:**  include the new class (7ff17fda)
* **cashback-value-exposed:**  using cashback exposed on event data instead of shop balance (#182) (f6b8234e)
* **flag:**  back the production flag (a33b0d68)

##### Other Changes

* Open-Pix/woocommerce-openpix into feature/reimplement-growth-cashback (a1d5f201)
* **plugin-js:**  remove beta flag of plugin (41085529)

##### Refactors

* **cashback:**
  *  stable plugin request (164c4601)
  *  simplify code (3bb1baff)

#### 1.11.1 (2021-11-11)

##### New Features

* **orderId:**  add orderId on comment (a7e8e6a3)

##### Bug Fixes

* **ersion:**  fix version (a32a5f5b)

#### 1.9.2 (2021-11-09)

##### New Features

* **readme:**  stable readme tag (0015c300)

##### Bug Fixes

* **status:**  change update_status to before a payment_complete (e6d9da81)

#### 1.9.1 (2021-11-08)

##### Build System / Dependencies

* **change-log:**
  *  v1.9.0 (93491eac)
  *  v1.8.1 (18b11623)
  *  v1.8.1 (26dba2a7)
  *  v1.8.1 (8fd3b658)

##### New Features

* **release:**  improve release (fe17bedc)
* **additionalInfo:**
  *  change order_id to Order (f55883ef)
  *  add order_id on additionalInformation (d53439f9)
* **installment:**  installment plugin (cc0fb31c)
* **webhookStatus:**  add webhookStatus field (bb88e2b3)
* **appID:**  improve AJAX of appID to customer (5f0c3958)
* **one-click-button:**  improve labels of one click button (7f4741e4)
* **authorization:**
  *  improve authorization validation (fa3718c4)
  *  get authorization by header or query string (56da9930)
* **checkout:**  add plugin js and improve correlationID (5c44b669)
* **charge:**  save pix key on meta data (004c002e)

##### Bug Fixes

* **protocol:**  remove every return of http (3cbbcc6f)
* **webhookStatus:**  fix correct label to webhookStatus (1eae0d53)
* **isActive:**  check if have some webhook active on api (9ef9792c)
* **errors:**  add suport to errors from api (b7beb7e1)
* **hasActiveWebhook:**  fix validation (40348f26)
* **one-click:**  small fixes (3ee1c0a9)

##### Other Changes

* **order:**  add order translation (4896d9d7)
* **one-click:**
  *  add english labels of webhook status (62b1fe58)
  *  add labels of webhook status (ed09f956)
  *  improve labels (5263b66c)
  *  resolve conflicts (58dbbe09)
  *  add new strings of webhook (784a5b84)
  *  add ajax refresh to hmac and webhook auth (3517da98)
  *  add button value (385937d8)
  *  improve json returns (aac13363)
  *  add appid validation (91116d1d)
  *  adjust title (ea7c338c)
  *  add edge case if webhook alredy configured (4a26f33d)
  *  prettier (0b56defa)
  *  add dinamic happy case scenario (5dbb68cf)
  *  add button to config webhook of customer (c065ff97)
* **authorization:**  add postman (9a3b7d24)
* **debug:**  remove debugs (7becfae8)

#### 1.9.0 (2021-10-29)

##### New Features

* **installment:**  installment plugin (cc0fb31c)
* **webhookStatus:**  add webhookStatus field (bb88e2b3)
* **appID:**  improve AJAX of appID to customer (5f0c3958)
* **one-click-button:** add webhook config one click button (7f4741e4)
* **authorization:**
  * improve authorization validation (fa3718c4)
  * get authorization by header or query string (56da9930)
* **checkout:**  add plugin js and improve correlationID (5c44b669)
* **charge:**  save pix key on meta data (004c002e)

### 1.8.0 (2021-09-23)

##### Chores

* **stuff:**  stuff (29828c74)

##### New Features

* **realtime:**  realtime flag (889d81bf)
* **upgrade:**  upgrade (fd49e41c)
* **order:**  success polling (c68b68ea)

##### Bug Fixes

* **i18n:**  i18n (b8f988f8)

### 1.7.0 (2021-09-21)

##### New Features

* **status:**
  * edit title of select (87bdf969)
  * add change status when paid (5b30a3a4)
* **remove:**  remove old approach (41a89a94)
* **stable:**  stable (2900287c)

##### Bug Fixes

* **logs:**  improve logs of creating pix (058358ad)
* **error:**  add logs and edit error message (11498e6c)
* **chargeCreate:**  remove dump of json error (f3dfc5dd)

##### Other Changes

* **pix:**  add i18n of error creating pix (0df0c360)
* **status:**  add status when paid i18n (031014b9)

#### 1.6.1 (2021-08-25)

##### New Features

* **header:**  add version and platform headers on plugin, see entria/feedback-server#25205 (1f371f14)

##### Bug Fixes

* **logs:**  remove logs (ccd3e838)
* **validate:**  improve validate on order data, fix entria/feedback-server#25290 (65bd1c51)

### 1.6.0 (2021-08-03)

##### New Features

* **bump:**  bump (3b2b815a)
* **clean:**  some cleanup (cc02abb3)
* **robust:**  even more robust (75e10038)
* **safe:**  be safe (5e70e352)

### 1.5.0 (2021-08-03)

##### Chores

* **debug:**  remove debug lines (c99d3041)

##### New Features

* **readme:**  bump to 1.5.0 and update readme (087b0dfc)
* **customer:**
  * add 55 on phone number (44d636c2)
  * person type (b953f561)

##### Bug Fixes

* **customer:**  for new order and reorder (79ab6663)

### 1.4.0 (2021-07-12)

##### New Features

* **bump:**  1.4.0 (99bd000a)
* **release:**  improve release process (f208e90c)

##### Bug Fixes

* **comment:**  be more robust on comment at most 140, see entria/feedback-server#24185 (d4cbafea)

#### 1.3.1 (2021-06-30)

##### New Features

* **new:**  v.1.3.0 (9a4903bd)
* **svn-assets:**  add new imgs (71ce3033)
* **webhook:**  return 200 to avoid webhook retry (4c057d74)

##### Bug Fixes

* **pix:**  better handling of detached pix, fix entria/feedback-server#23615 (496af3cb)

### 1.2.0 (2021-05-27)

##### New Features

* **readme:**  fix readme (3370ce3d)
* **webhook:**  safer on webhook handling, fix entria/feedback-server#23116 (fa45d282)
* **comment:**  remove some comments (5d73b8c7)

##### Bug Fixes

* **checks:**  fix checks (01c76320)
* **version:**
  * fix version (533470ba)
  * fix version number on php (c5fd02a3)

### 1.1.0 (2021-05-27)

##### New Features

* **release:**  release automation (745adb4b)
* **i18n:**
  * translate plugin (010bb00c)
  * i18n (de779d00)
  * add translation to OpenPix plugin (20ae838f)
* **status:**  let user customize order status, make wc-pending default, fix entria/feedback-server#23022 (b035bd5c)
* **safe:**
  * safe cents on wp, fix entria/feedback-server#23006 (fadaeefe)
  * safe js (2c0fc50d)
* **v1:**
  * 1.0.1 (6462a732)
  * v1 (c0ae3471)
* **responsive:**  fix wwocommerce responsive fix entria/feedback-server#22703 (9cb10c54)
* **global:**  avoid global functions, prefer static functions instead (431c2862)
* **pack:**  remove backup po pot files (ecbd0f79)
* **sanitize:**  sanitize text fields and email, fix entria/feedback-server#21955 (a3828e9a)
* **translate:**  add mising i18n (13a58394)
* **ipn:**
  * show proper ipn to be registered at OpenPix (eb6cbbeb)
  * add ipn handler for webhook (97f72134)
* **check:**  check if respones code is 200, and set production (14e25f1b)
* **cleanup:**  final adjusts (c32996bc)
* **instructions:**  improve instructoins (bb002f62)
* **extract:**  extract css to own file (936dd790)
* **class:**  use class name instead of directly style (1c9610f7)
* **js:**  move js to own file (09d23feb)
* **order:**  vanilla order (037854d8)
* **thank:**  add thank you page to show qrcode image and brcode (f08f2673)
* **plugin:**  use api to generate charge on process payment (d1121f46)
* **vendor:**  do not commit vendor (ca14e1f7)
* **process:**  implement php process_payment with correlation id (bae14bc7)
* **customer:**  handle customer and improve phone number handling (e7cfbd0a)
* **env:**  more structure (1ea52b9e)
* **value:**  get value and description (f27d5637)
* **appid:**  get app id from user defined value (5ef0ac75)
* **infra:**  husky, lint, env, webpack, serve (3e140391)
* **hijack:**  hijack place order button click (de59d520)
* **init:**  ༼ つ ◕_◕ ༽つ  WooCommerce OpenPix Plugin (ef782e46)

##### Bug Fixes

* **version:**  fix stable version and tested up wordpress, see entria/feedback-server#21955 (b70670c4)
* **i18n:**  fix i18n (ce007503)
* **defined:**  fix defined env (027da640)

#### 1.0.2

* Robust float to cents logic
* Be able to customize order status after Pix is emitted

#### 1.0.1

* Responsive improvement

#### 1.0.0

* First version
