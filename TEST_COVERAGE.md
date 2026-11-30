# Test Coverage Report

Last updated: 2026-11-30

## Coverage Summary

Overall coverage: 49%

## Detailed Coverage

```
/home/runner/work/cultivars-engine/cultivars-engine/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
============================= test session starts ==============================
platform linux -- Python 3.14.4, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/runner/work/cultivars-engine/cultivars-engine
configfile: pyproject.toml
plugins: anyio-4.16.0, hypothesis-6.170.23, asyncio-1.5.0, mock-3.17.0, cov-7.1.0, platformdirs-4.14.9
asyncio: mode=Mode.STRICT, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 175 items

src/cultivars_engine/__init__.py .                                       [  0%]
src/cultivars_engine/_core/_containers.py ...                            [  2%]
src/cultivars_engine/_core/_converters.py ...                            [  4%]
src/cultivars_engine/_core/_estimators.py .............................. [ 21%]
..............................                                           [ 38%]
src/cultivars_engine/_core/_loaders.py .                                 [ 38%]
src/cultivars_engine/_core/_matrices.py ........                         [ 43%]
src/cultivars_engine/_core/_polynomials.py ...                           [ 45%]
src/cultivars_engine/_core/_recursions.py .                              [ 45%]
src/cultivars_engine/_core/_reparams.py ...                              [ 47%]
src/cultivars_engine/_core/_samplers.py ..                               [ 48%]
src/cultivars_engine/_core/_scores.py .....                              [ 51%]
src/cultivars_engine/_core/_spectra.py .........                         [ 56%]
src/cultivars_engine/_core/_transforms.py ..........                     [ 62%]
src/cultivars_engine/_core/_validators.py ...................            [ 73%]
src/cultivars_engine/_core/_wavelets.py ...........                      [ 79%]
src/cultivars_engine/_internals/_assessments.py .......                  [ 83%]
src/cultivars_engine/_internals/_chains.py .                             [ 84%]
src/cultivars_engine/_internals/_coefficients.py .                       [ 84%]
src/cultivars_engine/_internals/_covariances.py .                        [ 85%]
src/cultivars_engine/_internals/_engines.py .                            [ 85%]
src/cultivars_engine/_internals/_filters.py .                            [ 86%]
src/cultivars_engine/_internals/_layouts.py .                            [ 86%]
src/cultivars_engine/_internals/_predictors.py ....                      [ 89%]
src/cultivars_engine/_internals/_priors.py ......                        [ 92%]
src/cultivars_engine/_internals/_simulators.py .....                     [ 95%]
src/cultivars_engine/_internals/_smoothers.py .                          [ 96%]
src/cultivars_engine/_internals/_systems.py .                            [ 96%]
src/cultivars_engine/typing/__init__.py .                                [ 97%]
src/cultivars_engine/warnings.py .....                                   [100%]

================================ tests coverage ================================
_______________ coverage: platform linux, python 3.14.4-final-0 ________________

Name                                                 Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------------
src/cultivars_engine/__about__.py                       10      0   100%
src/cultivars_engine/__init__.py                         3      0   100%
src/cultivars_engine/_core/__init__.py                   3      0   100%
src/cultivars_engine/_core/_containers.py              186     93    50%   65, 99, 104, 106, 111, 117-132, 136-138, 170-181, 193, 225, 251, 264-269, 309, 311, 375, 389-399, 414-426, 437-450, 459-496, 510-520, 534-536, 548
src/cultivars_engine/_core/_converters.py              114     73    36%   79, 85-88, 118-125, 149-154, 173-175, 187-189, 228-255, 271, 296, 300, 305, 321-336, 343-345, 350-353
src/cultivars_engine/_core/_defaults.py                144      0   100%
src/cultivars_engine/_core/_estimators.py             1235    423    66%   179, 189-190, 213, 239-257, 273-276, 309, 324-327, 334-347, 410-437, 462-477, 500-517, 541-544, 579-611, 623-624, 658, 667, 737, 748, 766, 814-860, 894, 962, 1014, 1047, 1081, 1089, 1125, 1129-1130, 1177, 1191-1194, 1199-1200, 1205, 1210, 1264, 1353-1354, 1429, 1489, 1492, 1494, 1523-1528, 1583, 1589-1591, 1597-1598, 1647, 1707, 1714-1716, 1719-1720, 1726, 1776-1777, 1807, 1818, 1820, 1828-1833, 1866, 1872, 1893, 1899-1900, 1924-1958, 1992, 1994-1997, 2008, 2010, 2068, 2070, 2113-2129, 2156-2187, 2204-2221, 2235-2262, 2344-2359, 2373-2377, 2404, 2408, 2531, 2587, 2634, 2653, 2722, 2731, 2737, 2789, 2837, 2847, 3015, 3021, 3025-3026, 3075-3085, 3237-3238, 3277, 3330, 3337, 3339, 3342-3343, 3351, 3442-3443
src/cultivars_engine/_core/_loaders.py                   7      0   100%
src/cultivars_engine/_core/_mappings.py                 34      0   100%
src/cultivars_engine/_core/_matrices.py                341    230    33%   97, 122-126, 147-148, 212, 246, 248, 270-278, 323, 345, 348, 360-365, 369, 399-411, 432-435, 465-481, 506-525, 542-551, 575-594, 599-603, 639-688, 708-709, 716, 726-735, 749-769, 779, 802-850, 875-908, 915-918, 943
src/cultivars_engine/_core/_notes.py                    18      0   100%
src/cultivars_engine/_core/_polynomials.py              93     51    45%   73, 100-111, 144-163, 195, 197, 199-206, 245, 248, 252, 277-279, 294-297, 315-319
src/cultivars_engine/_core/_protocols.py                61      0   100%
src/cultivars_engine/_core/_recursions.py               70     52    26%   68-84, 113-128, 152-157, 186-199
src/cultivars_engine/_core/_reparams.py                 46      5    89%   94, 112, 131, 137, 142
src/cultivars_engine/_core/_rotations.py                78     70    10%   59-61, 98-128, 178-229
src/cultivars_engine/_core/_samplers.py                357    307    14%   98-107, 122, 140-150, 166-216, 236-254, 276-325, 369-411, 428-429, 458-468, 496-507, 547-568, 598-600, 646-665, 702-704, 743-764, 804-824, 890-932, 960-963, 993-1013, 1053-1073, 1152, 1156-1157, 1162
src/cultivars_engine/_core/_scales.py                   11      8    27%   30-37
src/cultivars_engine/_core/_scores.py                   68     19    72%   63, 68, 125-133, 155-160, 231, 233
src/cultivars_engine/_core/_spectra.py                  97     38    61%   89, 115-129, 154-165, 187-192, 374-380, 402-406
src/cultivars_engine/_core/_transforms.py              125     33    74%   62, 89, 92, 115-126, 136-139, 168, 206, 210, 242, 279, 281, 285, 304-309, 435
src/cultivars_engine/_core/_types.py                    43      1    98%   40
src/cultivars_engine/_core/_validators.py              437    216    51%   101, 103, 124, 129, 131, 150-157, 178, 181, 206, 267-270, 292, 296, 298, 300, 333, 339, 341, 346, 394, 399, 401, 406, 448, 454-457, 462, 467, 469, 474, 476, 480, 527, 532, 535-536, 542, 551-552, 584-603, 625-636, 652-659, 681-705, 740-755, 794-843, 870-888, 912-923, 932-933, 952-955, 964, 966, 969, 974, 979, 1004, 1007, 1009, 1014, 1042, 1045, 1071-1073, 1075, 1108, 1113, 1152, 1157, 1188, 1193, 1195, 1199, 1204, 1206, 1234-1235, 1237, 1239, 1241, 1272, 1276, 1279, 1290, 1325, 1327, 1361, 1367, 1372, 1374, 1376, 1406, 1414-1415, 1445, 1458-1467, 1490, 1492, 1495, 1506-1508
src/cultivars_engine/_core/_wavelets.py                124      4    97%   71, 284-286
src/cultivars_engine/_internals/__init__.py              2      0   100%
src/cultivars_engine/_internals/_assessments.py         61      6    90%   303, 305, 315, 394, 447, 533
src/cultivars_engine/_internals/_chains.py              91     10    89%   315, 325-326, 428, 430, 437-438, 440, 445, 470
src/cultivars_engine/_internals/_coefficients.py        13      0   100%
src/cultivars_engine/_internals/_covariances.py        142     69    51%   163, 172, 187-190, 227, 230, 232, 269-285, 301, 356, 365, 375, 387, 397, 411-414, 423-428, 450-466, 486-507
src/cultivars_engine/_internals/_emitters.py           150    130    13%   89-90, 126-184, 222-233, 266-297, 332-362, 395-399, 434-474, 510-524
src/cultivars_engine/_internals/_engines.py             84      8    90%   86, 151, 153, 155, 182, 184, 188, 261
src/cultivars_engine/_internals/_filters.py             41      8    80%   120, 122, 129-133, 146
src/cultivars_engine/_internals/_fits.py               772     15    98%   285, 290, 350-352, 871, 876, 881, 907, 912, 974, 979, 984, 1630, 1734
src/cultivars_engine/_internals/_inferences.py          35     10    71%   70, 75, 80, 85, 90, 102, 110, 124, 137, 149
src/cultivars_engine/_internals/_layouts.py             29      1    97%   134
src/cultivars_engine/_internals/_levels.py              28      3    89%   102, 111, 120
src/cultivars_engine/_internals/_means.py              111     50    55%   163, 171, 202, 211, 223-225, 236-238, 246-248, 260-266, 323, 332, 341, 356-360, 371-382, 397-411, 422-423
src/cultivars_engine/_internals/_mixins.py             533    307    42%   76-77, 114, 119, 124, 144, 179, 187, 191, 220-221, 229, 244, 255, 284, 289, 307-323, 355-383, 424, 429, 434, 527, 540, 550, 563, 578-581, 597, 603-608, 612, 618, 622, 634, 648-650, 668-674, 693-697, 702, 707, 712, 717, 729-731, 750-757, 793-796, 812-823, 845-862, 888-898, 925-943, 962-967, 1087, 1091, 1112, 1116, 1121, 1126, 1140, 1145, 1164-1179, 1208-1210, 1241-1245, 1265-1267, 1292-1294, 1315-1331, 1361-1373, 1392-1397, 1430-1437, 1452, 1457, 1462, 1468, 1480, 1496, 1511, 1523, 1535, 1540, 1556, 1583, 1587, 1591-1602, 1622-1633, 1664-1692, 1744, 1759-1761, 1765, 1783-1785, 1818-1835, 1862-1878
src/cultivars_engine/_internals/_models.py            2799   2276    19%   316, 321, 333-334, 342, 378-387, 392, 397, 402, 413-424, 446-462, 477-481, 495, 524-532, 537, 542, 555-576, 591-596, 643-654, 662, 667, 672, 677, 689-733, 747-755, 800-803, 808, 813, 818, 823, 842-856, 899-908, 916, 921, 929-958, 977-984, 1034-1036, 1043, 1051-1056, 1069-1074, 1119-1126, 1131, 1136, 1160-1167, 1210-1219, 1224, 1229, 1244-1271, 1326-1337, 1342, 1347, 1368-1375, 1400-1421, 1443-1449, 1465-1468, 1479, 1483, 1496, 1539-1574, 1613-1702, 1747-1761, 1768, 1773, 1778, 1794-1838, 1871-1875, 1880, 1885, 1890, 1905-1937, 1955-1961, 2002, 2007, 2042-2056, 2090-2099, 2104, 2109, 2117, 2130, 2135, 2140, 2145, 2150, 2162, 2167, 2178, 2192, 2196-2197, 2217-2224, 2240-2241, 2260-2273, 2305-2327, 2338-2341, 2345-2354, 2386-2418, 2475-2490, 2499, 2504, 2509, 2514, 2519, 2524, 2535, 2539-2542, 2555-2559, 2576-2591, 2641-2650, 2658, 2663, 2668, 2673, 2678, 2689, 2693-2699, 2712-2713, 2730-2745, 2749-2759, 2850-2890, 2895, 2900, 2905, 2910, 2915, 2920, 2925, 2934, 2939, 2959-3004, 3046-3068, 3091-3119, 3166-3176, 3201-3212, 3258, 3308-3339, 3348, 3353, 3358, 3363, 3382-3389, 3409-3416, 3461-3470, 3481-3519, 3572-3580, 3585, 3596-3622, 3641-3655, 3723-3734, 3750, 3767, 3787, 3824-3835, 3869-3886, 3922-3991, 4047, 4060, 4081-4104, 4123-4149, 4209-4224, 4229, 4261-4298, 4324-4411, 4454-4482, 4540, 4544-4545, 4573-4584, 4611-4628, 4656-4727, 4773-4833, 4889-4897, 4902, 4907, 4912, 4963-4981, 4990, 4995, 5000, 5005, 5018-5022, 5035-5051, 5065-5079, 5103-5114, 5130-5144, 5161-5192, 5219-5226, 5249-5314, 5380-5398, 5403, 5415-5420, 5434-5439, 5452-5456, 5490-5581, 5649-5682, 5704-5720, 5739-5752, 5757, 5779-5788, 5809-5824, 5853-5860, 5882-5890, 5951-6034, 6095-6105, 6135-6153, 6183-6234, 6287-6310, 6338-6399, 6453-6468, 6473, 6478, 6483, 6491-6503, 6556-6570, 6575, 6580, 6585, 6590, 6594, 6599, 6632-6655, 6674, 6692, 6711-6722, 6728-6734, 6761-6778, 6802-6869, 6905-6923, 6952-6956, 6961, 6990, 7015-7065, 7108-7142, 7147, 7152, 7170-7191, 7246-7268, 7273, 7278, 7283, 7288, 7304, 7316, 7339-7367, 7378-7389, 7401-7409, 7422-7435, 7460-7476, 7490-7494, 7505-7507, 7515-7522, 7538-7549, 7573-7600, 7636-7650, 7725-7813, 7840-7848, 7886-7891, 7896, 7901, 7905, 7913-7930, 7985-8006, 8011, 8016, 8021, 8053-8172
src/cultivars_engine/_internals/_moments.py             39      0   100%
src/cultivars_engine/_internals/_objectives.py         733    372    49%   120, 250, 255, 260, 264, 276-278, 296-303, 324-327, 364, 369-371, 375, 389-394, 416-418, 430-431, 449-452, 492, 496, 510-514, 531, 546, 564-569, 605, 610, 614, 626, 637, 675-679, 716-734, 756-757, 778-781, 809-810, 832, 855-858, 914, 926, 940-943, 955-956, 970-972, 983, 1040, 1052, 1063-1066, 1078-1079, 1095-1099, 1110, 1155, 1167, 1178-1180, 1192, 1205-1217, 1266-1274, 1278-1285, 1299, 1312-1328, 1375-1377, 1394, 1407-1417, 1449-1451, 1467, 1480-1487, 1518-1519, 1523-1534, 1549-1569, 1590-1600, 1633-1668, 1680-1694, 1707-1715, 1764-1768, 1783-1789, 1845, 1857, 1870-1882, 1913, 1917-1929, 1944, 1963-1974, 2010, 2014-2021, 2033-2041, 2060, 2087, 2099, 2112-2129, 2171, 2175, 2184-2192, 2204, 2223-2237
src/cultivars_engine/_internals/_parameters.py         161      4    98%   514, 523, 532, 613
src/cultivars_engine/_internals/_posteriors.py         342    158    54%   125, 231-236, 394, 444-467, 493, 497, 506-511, 525, 542, 552, 569, 579, 588, 597, 633-653, 682-699, 710-711, 736-785, 885, 906, 918, 933, 946, 955, 964, 974, 990, 1021-1036, 1046-1047, 1070-1089, 1235-1248, 1260, 1264, 1283-1284, 1308, 1318, 1328, 1341, 1352, 1384-1395, 1421-1427, 1442-1449
src/cultivars_engine/_internals/_predictors.py          57      3    95%   133, 148, 337
src/cultivars_engine/_internals/_priors.py             155     29    81%   258, 376, 411, 550-558, 619, 704, 721, 740-747, 760-763, 975, 1058
src/cultivars_engine/_internals/_results.py            654    236    64%   154, 159, 164, 169, 583-587, 592, 606, 616-619, 692, 710-715, 726, 730-736, 745, 754, 758-759, 782, 809, 932-933, 960-963, 973, 978, 983, 995, 999, 1004-1012, 1032, 1041-1042, 1055, 1270, 1330-1331, 1340, 1345, 1350, 1362, 1378-1390, 1423-1425, 1439-1441, 1474-1529, 1544-1559, 1578, 1587, 1595, 1606-1607, 1629, 1709, 1713, 1718, 1732-1747, 1815, 1820, 1825, 1829-1831, 1847-1855, 1870-1873, 1890-1897, 1920-1937, 1974-1980, 2012-2020, 2050-2051, 2077-2097, 2122-2123, 2140-2147, 2163-2169
src/cultivars_engine/_internals/_selections.py         186     80    57%   144, 158-163, 178, 188, 204-205, 214-215, 318, 329, 357-424, 513, 539-554, 579-580, 596-604, 682-684, 693, 702, 716-718, 727-746
src/cultivars_engine/_internals/_simulators.py         208    115    45%   153, 187-207, 246-269, 309-330, 376, 378, 388, 392, 420-423, 473-519, 565, 568, 585, 633, 635
src/cultivars_engine/_internals/_smoothers.py           27      1    96%   107
src/cultivars_engine/_internals/_solutions.py           39      1    97%   139
src/cultivars_engine/_internals/_solvers.py            190    166    13%   99-108, 123-124, 169-213, 254-280, 326-355, 407-439, 477-518, 551-600
src/cultivars_engine/_internals/_specifications.py      25      5    80%   169, 183, 195, 210, 222
src/cultivars_engine/_internals/_states.py              47      0   100%
src/cultivars_engine/_internals/_substrates.py         860    640    26%   106, 112, 124, 136, 149, 235-289, 312-320, 340-349, 361-366, 373, 378, 383, 399, 413-418, 432-494, 521-523, 544-545, 559-589, 605-620, 637-641, 655-669, 689-698, 723-735, 786-820, 839-850, 871-875, 950-981, 986, 991, 996, 1001, 1006, 1011, 1016, 1021, 1026, 1045-1053, 1064-1066, 1082-1083, 1102, 1114, 1126, 1146-1156, 1168, 1180, 1280, 1290, 1292, 1294, 1298, 1305, 1320, 1325, 1330, 1347, 1351, 1368-1369, 1396-1402, 1423-1438, 1459-1481, 1504-1505, 1515-1523, 1534-1541, 1574-1604, 1631-1644, 1672-1679, 1714-1731, 1747, 1768, 1791, 1875, 1877, 1879, 1892-1917, 1925, 1991-2070, 2123-2149, 2225-2278, 2283, 2288, 2293, 2298, 2315-2405, 2431-2438, 2450
src/cultivars_engine/_internals/_systems.py             84     21    75%   134-141, 158-175
src/cultivars_engine/_internals/_tests.py              261    117    55%   187, 192, 209-222, 238-261, 330-336, 350, 354, 358, 362, 397, 401, 405-406, 458, 525-537, 541-543, 547-551, 555, 559, 563-564, 568, 578, 612, 616, 672, 676, 795-827, 846, 851, 862-868, 873, 882, 893-894, 903-964
src/cultivars_engine/exceptions.py                       6      0   100%
src/cultivars_engine/summary.py                          7      0   100%
src/cultivars_engine/typing/__init__.py                  3      0   100%
src/cultivars_engine/warnings.py                         6      0   100%
----------------------------------------------------------------------------------
TOTAL                                                12686   6464    49%
Coverage HTML written to dir htmlcov
Coverage XML written to file coverage.xml
============================= 175 passed in 9.93s ==============================
```

## Running Test Coverage Locally

To run the test suite with coverage:

```bash
pytest --doctest-modules src/cultivars_engine --cov=src/cultivars_engine
```

For a detailed HTML report:

```bash
pytest --doctest-modules src/cultivars_engine --cov=src/cultivars_engine --cov-report=html
```

Then open `htmlcov/index.html` in your browser to view the report.

## Coverage Goals

- Maintain at least 80% overall coverage
- All public APIs should have 100% coverage
- Focus on testing edge cases and error conditions
