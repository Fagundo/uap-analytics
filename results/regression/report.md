# Regression check

Each committed result rerun from the current code and data and compared value by value (relative tolerance 1e-5; run metadata ignored). A raw file that differs from the one the baseline used is listed as a warning; the split still passes when every value matches.

| Hypothesis | Split | Compared with | Result | Values differing | New fields | Inputs | Raw files changed | Minutes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H-celebrate-01 | confirm | baseline | same | 0 | 0 | match | 0 | 0.1 |
| H-celebrate-01 | explore | baseline | same | 0 | 0 | match | 0 | 0.1 |
| H-geo-01 | confirm | baseline | same | 0 | 0 | match | 0 | 0.2 |
| H-geo-01 | explore | baseline | same | 0 | 0 | match | 0 | 0.2 |
| H-install-01 | confirm | baseline | same | 0 | 0 | match | 0 | 3.3 |
| H-install-01 | explore | baseline | same | 0 | 0 | match | 0 | 3.2 |
| H-launch-01 | confirm | baseline | same | 0 | 0 | match | 0 | 0.5 |
| H-launch-01 | explore | baseline | same | 0 | 0 | match | 0 | 0.4 |
| H-persist-01 | confirm | baseline | CHANGED | 11 | 0 | match | 0 | 1.1 |
| H-persist-01 | explore | baseline | CHANGED | 12 | 0 | match | 0 | 0.5 |
| H-rockage-01 | confirm | baseline | same | 0 | 0 | match | 0 | 4.6 |
| H-rockage-01 | explore | baseline | same | 0 | 0 | match | 0 | 4.7 |
| H-rockage-01 | holdout | baseline | same | 0 | 0 | match | 0 | 4.8 |
| H-rockera-01 | explore | baseline | same | 0 | 0 | match | 0 | 30.4 |
| H-rocktype-01 | confirm | baseline | same | 0 | 0 | match | 0 | 17.1 |
| H-rocktype-01 | explore | baseline | same | 0 | 0 | match | 0 | 17.5 |
| H-rocktype-01 | holdout | baseline | same | 0 | 0 | match | 0 | 18.1 |
| H-volcano-01 | confirm | baseline | CHANGED | 17 | 0 | match | 0 | 3.0 |
| H-volcano-01 | explore | baseline | CHANGED | 17 | 0 | match | 0 | 2.2 |

## H-persist-01 confirm

- tests.persistence.checks.local.rate_ratio: committed 1.1885474837014762, now 1.1898281677608329
- tests.persistence.checks.reporting_propensity.rate_ratio: committed 1.1785045876381623, now 1.180007799299359
- tests.persistence.tiers.all.terms[0].ci_high: committed 1.2378250643511675, now 1.2387894058182225
- tests.persistence.tiers.all.terms[0].ci_low: committed 1.1539315780809527, now 1.1562208942871475
- tests.persistence.tiers.all.terms[0].rate_ratio: committed 1.19514243079848, now 1.1967932965339458
- tests.persistence.tiers.filtered.terms[0].ci_high: committed 1.235344820793879, now 1.2363342097963845
- tests.persistence.tiers.filtered.terms[0].ci_low: committed 1.1505529075173722, now 1.1528458666131367
- tests.persistence.tiers.filtered.terms[0].rate_ratio: committed 1.1921952756788312, now 1.1938604539543893
- tests.persistence.tiers.high_quality.terms[0].ci_high: committed 1.1615193971315603, now 1.1621422049584833
- tests.persistence.tiers.high_quality.terms[0].ci_low: committed 1.0898849339542165, now 1.090037772390582
- tests.persistence.tiers.high_quality.terms[0].rate_ratio: committed 1.1251322106442745, now 1.1255127277352417

## H-persist-01 explore

- tests.persistence.checks.local.rate_ratio: committed 1.1472933771625609, now 1.147591195671422
- tests.persistence.checks.reporting_propensity.rate_ratio: committed 1.1327475049703222, now 1.1333695635309575
- tests.persistence.tiers.all.terms[0].ci_high: committed 1.1966037701063652, now 1.1981062289956055
- tests.persistence.tiers.all.terms[0].ci_low: committed 1.1195754365237132, now 1.1190907602672493
- tests.persistence.tiers.all.terms[0].rate_ratio: committed 1.1574490002858677, now 1.1579246999212078
- tests.persistence.tiers.filtered.terms[0].ci_high: committed 1.1851959642245324, now 1.1862946333542843
- tests.persistence.tiers.filtered.terms[0].ci_low: committed 1.1106605195754435, now 1.109801830882743
- tests.persistence.tiers.filtered.terms[0].rate_ratio: committed 1.147323130344864, now 1.1474109795809682
- tests.persistence.tiers.high_quality.terms[0].ci_high: committed 1.180574861966964, now 1.1813625522429219
- tests.persistence.tiers.high_quality.terms[0].ci_low: committed 1.0941204602891919, now 1.0925608477519588
- tests.persistence.tiers.high_quality.terms[0].p_value: committed 4.2138983789616134e-11, now 1.547755390105366e-10
- tests.persistence.tiers.high_quality.terms[0].rate_ratio: committed 1.1365258956051745, now 1.1360943937811439

## H-volcano-01 confirm

- tests.proximity.checks.shift_test.null_median_rate_ratio: committed 1.0423891201048665, now 1.0435713171648975
- tests.proximity.checks.shift_test.p_value: committed 0.31343283582089554, now 0.17412935323383086
- tests.proximity.checks.shift_test.rate_ratio: committed 1.0721545981653369, now 1.1058950616186112
- tests.proximity.p_bh: committed 0.5336614439758512, now 0.29869625679351886
- tests.proximity.power: committed 0.08963835914106255, now 0.09595349824546884
- tests.proximity.tiers.all.terms[0].ci_high: committed 1.3217802001437753, now 1.3241622033702272
- tests.proximity.tiers.all.terms[0].ci_low: committed 0.8592795443965499, now 0.917207332439723
- tests.proximity.tiers.all.terms[0].p_value: committed 0.5622776818634684, now 0.2995493681746466
- tests.proximity.tiers.all.terms[0].rate_ratio: committed 1.0657291814396017, now 1.102057749063411
- tests.proximity.tiers.filtered.terms[0].ci_high: committed 1.3351658839164458, now 1.3370791247300262
- tests.proximity.tiers.filtered.terms[0].ci_low: committed 0.8609533064125322, now 0.9146832559811091
- tests.proximity.tiers.filtered.terms[0].p_value: committed 0.5336614439758512, now 0.29869625679351886
- tests.proximity.tiers.filtered.terms[0].rate_ratio: committed 1.0721545981653369, now 1.1058950616186112
- tests.proximity.tiers.high_quality.terms[0].ci_high: committed 1.3560427568114561, now 1.3514610217607874
- tests.proximity.tiers.high_quality.terms[0].ci_low: committed 0.8834594424739539, now 0.944517291427082
- tests.proximity.tiers.high_quality.terms[0].p_value: committed 0.40858736888436853, now 0.18173955576145695
- tests.proximity.tiers.high_quality.terms[0].rate_ratio: committed 1.0945358732830517, now 1.1298133933277545

## H-volcano-01 explore

- tests.proximity.checks.shift_test.null_median_rate_ratio: committed 1.0804595980027256, now 1.0967359414249633
- tests.proximity.checks.shift_test.p_value: committed 0.6368159203980099, now 0.43781094527363185
- tests.proximity.checks.shift_test.rate_ratio: committed 1.0624749699203617, now 1.1055392085654274
- tests.proximity.p_bh: committed 0.3542514143669844, now 0.10346816054118714
- tests.proximity.power: committed 0.30747836109889054, now 0.33972535715676233
- tests.proximity.tiers.all.terms[0].ci_high: committed 1.217357813343544, now 1.263744056513342
- tests.proximity.tiers.all.terms[0].ci_low: committed 0.947203365659186, now 0.991515270357831
- tests.proximity.tiers.all.terms[0].p_value: committed 0.26587761368735363, now 0.06841209586119221
- tests.proximity.tiers.all.terms[0].rate_ratio: committed 1.0738181494138157, now 1.1193844423864967
- tests.proximity.tiers.filtered.terms[0].ci_high: committed 1.207819815696694, now 1.2474548714674638
- tests.proximity.tiers.filtered.terms[0].ci_low: committed 0.9346204185730544, now 0.9797684626760863
- tests.proximity.tiers.filtered.terms[0].p_value: committed 0.3542514143669844, now 0.10346816054118714
- tests.proximity.tiers.filtered.terms[0].rate_ratio: committed 1.0624749699203617, now 1.1055392085654274
- tests.proximity.tiers.high_quality.terms[0].ci_high: committed 1.115200678029249, now 1.1490260539666135
- tests.proximity.tiers.high_quality.terms[0].ci_low: committed 0.9118058397048749, now 0.9507166922105438
- tests.proximity.tiers.high_quality.terms[0].p_value: committed 0.8708258720750777, now 0.3605726316966611
- tests.proximity.tiers.high_quality.terms[0].rate_ratio: committed 1.0083880655134239, now 1.045178572919897
