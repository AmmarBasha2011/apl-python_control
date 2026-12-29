Last updated: 2026-12-02

# مكتبة python_control للغة APL

أنظمة التحكم. كلمات عربية للغة APL تلف حزمة Python الحقيقية `control`.

## التثبيت

```
عمار مكتبة تحميل python_control
```

أو من داخل مشروعك:

```apl
استورد control
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `control`، فلازم تكون متسطبة:

```
pip install control
```

## الكلمات اللي بتضيفها

**282 عنصراً عربياً** (الدوال: 282، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كونترول_إعداد_افتراضي_قاموس` | `control.config.DefaultDict` | دالة |
| `كونترول_إعداد_افتراضي_قاموس_جلب` | `control.config.DefaultDict.get` | دالة |
| `كونترول_إعداد_ريسيت_ديفاولتس` | `control.config.reset_defaults` | دالة |
| `كونترول_إعداد_ضبط_ديفاولتس` | `control.config.set_defaults` | دالة |
| `كونترول_إعداد_وس_فبس_ديفاولتس` | `control.config.use_fbs_defaults` | دالة |
| `كونترول_إعداد_وس_ليجاسي_ديفاولتس` | `control.config.use_legacy_defaults` | دالة |
| `كونترول_إعداد_وس_ماتلاب_ديفاولتس` | `control.config.use_matlab_defaults` | دالة |
| `كونترول_استثناء_بانداس_تشيك` | `control.exception.pandas_check` | دالة |
| `كونترول_استثناء_سليكوت_تشيك` | `control.exception.slycot_check` | دالة |
| `كونترول_استثناء_كفكسوبت_تشيك` | `control.exception.cvxopt_check` | دالة |
| `كونترول_استثناء_كونترول_MIMO_نوت_يمبليمينتيد` | `control.exception.ControlMIMONotImplemented` | دالة |
| `كونترول_استثناء_كونترول_ارجومينت` | `control.exception.ControlArgument` | دالة |
| `كونترول_استثناء_كونترول_ديمينسيون` | `control.exception.ControlDimension` | دالة |
| `كونترول_استثناء_كونترول_سليكوت` | `control.exception.ControlSlycot` | دالة |
| `كونترول_استثناء_كونترول_فهرس_خطأ` | `control.exception.ControlIndexError` | دالة |
| `كونترول_استثناء_كونترول_نوت_يمبليمينتيد` | `control.exception.ControlNotImplemented` | دالة |
| `كونترول_باسيفيتي_جلب_اوتبوت_فب_فهرس` | `control.passivity.get_output_fb_index` | دالة |
| `كونترول_باسيفيتي_جلب_ديريكتيونال_فهرس` | `control.passivity.get_directional_index` | دالة |
| `كونترول_باسيفيتي_جلب_ريلاتيف_فهرس` | `control.passivity.get_relative_index` | دالة |
| `كونترول_باسيفيتي_جلب_كومبينيد_يو_فهرس` | `control.passivity.get_combined_io_index` | دالة |
| `كونترول_باسيفيتي_جلب_ينبوت_ف_فهرس` | `control.passivity.get_input_ff_index` | دالة |
| `كونترول_باسيفيتي_سولف_باسيفيتي_LMI` | `control.passivity.solve_passivity_LMI` | دالة |
| `كونترول_باسيفيتي_يسباسيف` | `control.passivity.ispassive` | دالة |
| `كونترول_بدالج_ألحق` | `control.bdalg.append` | دالة |
| `كونترول_بدالج_باراليل` | `control.bdalg.parallel` | دالة |
| `كونترول_بدالج_سيريس` | `control.bdalg.series` | دالة |
| `كونترول_بدالج_فيدباك` | `control.bdalg.feedback` | دالة |
| `كونترول_بدالج_قسّم_تف` | `control.bdalg.split_tf` | دالة |
| `كونترول_بدالج_كومبين_تف` | `control.bdalg.combine_tf` | دالة |
| `كونترول_بدالج_كونيكت` | `control.bdalg.connect` | دالة |
| `كونترول_بدالج_نيجات` | `control.bdalg.negate` | دالة |
| `كونترول_تأخير_باد` | `control.delay.pade` | دالة |
| `كونترول_تيميبلوت_كومبين_وقت_ريسبونسيس` | `control.timeplot.combine_time_responses` | دالة |
| `كونترول_تيميبلوت_وقت_ريسبونس_بلوت` | `control.timeplot.time_response_plot` | دالة |
| `كونترول_تيميريسب_ستيب_ريسبونس` | `control.timeresp.step_response` | دالة |
| `كونترول_تيميريسب_ستيب_معلومات` | `control.timeresp.step_info` | دالة |
| `كونترول_تيميريسب_فورسيد_ريسبونس` | `control.timeresp.forced_response` | دالة |
| `كونترول_تيميريسب_وقت_ريسبونس_بيانات` | `control.timeresp.TimeResponseData` | دالة |
| `كونترول_تيميريسب_وقت_ريسبونس_بيانات_إلى_بانداس` | `control.timeresp.TimeResponseData.to_pandas` | دالة |
| `كونترول_تيميريسب_وقت_ريسبونس_بيانات_بلوت` | `control.timeresp.TimeResponseData.plot` | دالة |
| `كونترول_تيميريسب_وقت_ريسبونس_قائمة` | `control.timeresp.TimeResponseList` | دالة |
| `كونترول_تيميريسب_وقت_ريسبونس_قائمة_بلوت` | `control.timeresp.TimeResponseList.plot` | دالة |
| `كونترول_تيميريسب_يمبولس_ريسبونس` | `control.timeresp.impulse_response` | دالة |
| `كونترول_جريد_زجريد` | `control.grid.zgrid` | دالة |
| `كونترول_جريد_سجريد` | `control.grid.sgrid` | دالة |
| `كونترول_جريد_فورماتير_DMS` | `control.grid.FormatterDMS` | دالة |
| `كونترول_جريد_موديفيد_يكستريم_فيندير_دورة` | `control.grid.ModifiedExtremeFinderCycle` | دالة |
| `كونترول_جريد_نوجريد` | `control.grid.nogrid` | دالة |
| `كونترول_دتيم_عينة_سيستيم` | `control.dtime.sample_system` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون` | `control.descfcn.describing_function` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_بلوت` | `control.descfcn.describing_function_plot` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_ريسبونس` | `control.descfcn.DescribingFunctionResponse` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_ريسبونس_2` | `control.descfcn.describing_function_response` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_ريسبونس_بلوت` | `control.descfcn.DescribingFunctionResponse.plot` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_نونلينيريتي` | `control.descfcn.DescribingFunctionNonlinearity` | دالة |
| `كونترول_ديسكفكن_ديسكريبينج_فونكتيون_نونلينيريتي_ديسكريبينج_فونكتيون` | `control.descfcn.DescribingFunctionNonlinearity.describing_function` | دالة |
| `كونترول_ديسكفكن_ريلي_هيستيريسيس_نونلينيريتي` | `control.descfcn.relay_hysteresis_nonlinearity` | دالة |
| `كونترول_ديسكفكن_ريلي_هيستيريسيس_نونلينيريتي_ديسكريبينج_فونكتيون` | `control.descfcn.relay_hysteresis_nonlinearity.describing_function` | دالة |
| `كونترول_ديسكفكن_ساتوراتيون_نونلينيريتي` | `control.descfcn.saturation_nonlinearity` | دالة |
| `كونترول_ديسكفكن_ساتوراتيون_نونلينيريتي_ديسكريبينج_فونكتيون` | `control.descfcn.saturation_nonlinearity.describing_function` | دالة |
| `كونترول_ديسكفكن_فريكتيون_باكلاش_نونلينيريتي` | `control.descfcn.friction_backlash_nonlinearity` | دالة |
| `كونترول_ديسكفكن_فريكتيون_باكلاش_نونلينيريتي_ديسكريبينج_فونكتيون` | `control.descfcn.friction_backlash_nonlinearity.describing_function` | دالة |
| `كونترول_روبوست_اوجو` | `control.robust.augw` | دالة |
| `كونترول_روبوست_ميكسين` | `control.robust.mixsyn` | دالة |
| `كونترول_روبوست_ه_2_سين` | `control.robust.h2syn` | دالة |
| `كونترول_روبوست_هينفسين` | `control.robust.hinfsyn` | دالة |
| `كونترول_ستاتيسب_تف_2_س` | `control.statesp.tf2ss` | دالة |
| `كونترول_ستاتيسب_تف_2_يو` | `control.statesp.tf2io` | دالة |
| `كونترول_ستاتيسب_حالة_سباك` | `control.statesp.StateSpace` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_ألحق` | `control.statesp.StateSpace.append` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_اوتبوت` | `control.statesp.StateSpace.output` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_بوليس` | `control.statesp.StateSpace.poles` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_دكجين` | `control.statesp.StateSpace.dcgain` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_ديناميكس` | `control.statesp.StateSpace.dynamics` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_ريتورن_سيبي_سيجنال_LTI` | `control.statesp.StateSpace.returnScipySignalLTI` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_زيروس` | `control.statesp.StateSpace.zeros` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_سليكوت_لاوب` | `control.statesp.StateSpace.slycot_laub` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_عينة` | `control.statesp.StateSpace.sample` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_فريقريسب` | `control.statesp.StateSpace.freqresp` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_فيدباك` | `control.statesp.StateSpace.feedback` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_لفت` | `control.statesp.StateSpace.lft` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_مينريل` | `control.statesp.StateSpace.minreal` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_هورنير` | `control.statesp.StateSpace.horner` | دالة |
| `كونترول_ستاتيسب_حالة_سباك_ينيتيال_ريسبونس` | `control.statesp.StateSpace.initial_response` | دالة |
| `كونترول_ستاتيسب_درس` | `control.statesp.drss` | دالة |
| `كونترول_ستاتيسب_رس` | `control.statesp.rss` | دالة |
| `كونترول_ستاتيسب_س` | `control.statesp.ss` | دالة |
| `كونترول_ستاتيسب_س_2_يو` | `control.statesp.ss2io` | دالة |
| `كونترول_ستاتيسب_سداتا` | `control.statesp.ssdata` | دالة |
| `كونترول_ستاتيسب_سومينج_جونكتيون` | `control.statesp.summing_junction` | دالة |
| `كونترول_ستاتيسب_لينفنورم` | `control.statesp.linfnorm` | دالة |
| `كونترول_ستاتيسب_لينير_IC_سيستيم` | `control.statesp.LinearICSystem` | دالة |
| `كونترول_ستاتيفبك_إنشاء_ستاتيفبك_يوسيستيم` | `control.statefbk.create_statefbk_iosystem` | دالة |
| `كونترول_ستاتيفبك_بلاك` | `control.statefbk.place` | دالة |
| `كونترول_ستاتيفبك_بلاك_اكير` | `control.statefbk.place_acker` | دالة |
| `كونترول_ستاتيفبك_بلاك_فارجا` | `control.statefbk.place_varga` | دالة |
| `كونترول_ستاتيفبك_جرام` | `control.statefbk.gram` | دالة |
| `كونترول_ستاتيفبك_دلقر` | `control.statefbk.dlqr` | دالة |
| `كونترول_ستاتيفبك_كترب` | `control.statefbk.ctrb` | دالة |
| `كونترول_ستاتيفبك_لقر` | `control.statefbk.lqr` | دالة |
| `كونترول_ستاتيفبك_وبسف` | `control.statefbk.obsv` | دالة |
| `كونترول_ستوتشسيس_إنشاء_يستيماتور_يوسيستيم` | `control.stochsys.create_estimator_iosystem` | دالة |
| `كونترول_ستوتشسيس_دلق` | `control.stochsys.dlqe` | دالة |
| `كونترول_ستوتشسيس_كوريلاتيون` | `control.stochsys.correlation` | دالة |
| `كونترول_ستوتشسيس_لق` | `control.stochsys.lqe` | دالة |
| `كونترول_ستوتشسيس_وهيت_نويس` | `control.stochsys.white_noise` | دالة |
| `كونترول_سيسنورم_سيستيم_نورم` | `control.sysnorm.system_norm` | دالة |
| `كونترول_فاسيبلوت_بوكس_جريد` | `control.phaseplot.box_grid` | دالة |
| `كونترول_فاسيبلوت_بوكسجريد` | `control.phaseplot.boxgrid` | دالة |
| `كونترول_فاسيبلوت_ستريمبلوت` | `control.phaseplot.streamplot` | دالة |
| `كونترول_فاسيبلوت_ستريملينيس` | `control.phaseplot.streamlines` | دالة |
| `كونترول_فاسيبلوت_سيباراتريسيس` | `control.phaseplot.separatrices` | دالة |
| `كونترول_فاسيبلوت_سيركليجريد` | `control.phaseplot.circlegrid` | دالة |
| `كونترول_فاسيبلوت_فاس_بلان_بلوت` | `control.phaseplot.phase_plane_plot` | دالة |
| `كونترول_فاسيبلوت_فاس_بلوت` | `control.phaseplot.phase_plot` | دالة |
| `كونترول_فاسيبلوت_فيكتورفيلد` | `control.phaseplot.vectorfield` | دالة |
| `كونترول_فاسيبلوت_ميشجريد` | `control.phaseplot.meshgrid` | دالة |
| `كونترول_فاسيبلوت_يكويلبوينتس` | `control.phaseplot.equilpoints` | دالة |
| `كونترول_فرداتا_فرد` | `control.frdata.frd` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات` | `control.frdata.FrequencyResponseData` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_ألحق` | `control.frdata.FrequencyResponseData.append` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_إلى_بانداس` | `control.frdata.FrequencyResponseData.to_pandas` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_بلوت` | `control.frdata.FrequencyResponseData.plot` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_فريقريسب` | `control.frdata.FrequencyResponseData.freqresp` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_فيدباك` | `control.frdata.FrequencyResponseData.feedback` | دالة |
| `كونترول_فرداتا_فريكوينسي_ريسبونس_بيانات_يفال` | `control.frdata.FrequencyResponseData.eval` | دالة |
| `كونترول_فريقبلوت_بود_بلوت` | `control.freqplot.bode_plot` | دالة |
| `كونترول_فريقبلوت_جانجوف_4_بلوت` | `control.freqplot.gangof4_plot` | دالة |
| `كونترول_فريقبلوت_جانجوف_4_ريسبونس` | `control.freqplot.gangof4_response` | دالة |
| `كونترول_فريقبلوت_جلب_بو_1000` | `control.freqplot.get_pow1000` | دالة |
| `كونترول_فريقبلوت_جين_بريفيكس` | `control.freqplot.gen_prefix` | دالة |
| `كونترول_فريقبلوت_سينجولار_قيم_بلوت` | `control.freqplot.singular_values_plot` | دالة |
| `كونترول_فريقبلوت_سينجولار_قيم_ريسبونس` | `control.freqplot.singular_values_response` | دالة |
| `كونترول_فريقبلوت_فريكوينسي_ريسبونس_قائمة` | `control.freqplot.FrequencyResponseList` | دالة |
| `كونترول_فريقبلوت_فريكوينسي_ريسبونس_قائمة_بلوت` | `control.freqplot.FrequencyResponseList.plot` | دالة |
| `كونترول_فريقبلوت_نيكويست_بلوت` | `control.freqplot.nyquist_plot` | دالة |
| `كونترول_فريقبلوت_نيكويست_ريسبونس` | `control.freqplot.nyquist_response` | دالة |
| `كونترول_فريقبلوت_نيكويست_ريسبونس_بيانات` | `control.freqplot.NyquistResponseData` | دالة |
| `كونترول_فريقبلوت_نيكويست_ريسبونس_بيانات_بلوت` | `control.freqplot.NyquistResponseData.plot` | دالة |
| `كونترول_فريقبلوت_نيكويست_ريسبونس_قائمة` | `control.freqplot.NyquistResponseList` | دالة |
| `كونترول_فريقبلوت_نيكويست_ريسبونس_قائمة_بلوت` | `control.freqplot.NyquistResponseList.plot` | دالة |
| `كونترول_فلاتسيس_باسيس_باسيس_فاميلي` | `control.flatsys.basis.BasisFamily` | دالة |
| `كونترول_فلاتسيس_باسيس_باسيس_فاميلي_فار_نكويفس` | `control.flatsys.basis.BasisFamily.var_ncoefs` | دالة |
| `كونترول_فلاتسيس_باسيس_باسيس_فاميلي_يفال` | `control.flatsys.basis.BasisFamily.eval` | دالة |
| `كونترول_فلاتسيس_باسيس_باسيس_فاميلي_يفال_ديريف` | `control.flatsys.basis.BasisFamily.eval_deriv` | دالة |
| `كونترول_فلاتسيس_بسبلين_B_سبلين_فاميلي` | `control.flatsys.bspline.BSplineFamily` | دالة |
| `كونترول_فلاتسيس_بسبلين_B_سبلين_فاميلي_يفال_ديريف` | `control.flatsys.bspline.BSplineFamily.eval_deriv` | دالة |
| `كونترول_فلاتسيس_بولي_بولي_فاميلي` | `control.flatsys.poly.PolyFamily` | دالة |
| `كونترول_فلاتسيس_بولي_بولي_فاميلي_يفال_ديريف` | `control.flatsys.poly.PolyFamily.eval_deriv` | دالة |
| `كونترول_فلاتسيس_بيزير_بيزير_فاميلي` | `control.flatsys.bezier.BezierFamily` | دالة |
| `كونترول_فلاتسيس_بيزير_بيزير_فاميلي_يفال_ديريف` | `control.flatsys.bezier.BezierFamily.eval_deriv` | دالة |
| `كونترول_فلاتسيس_سيستراج_سيستيم_تراجيكتوري` | `control.flatsys.systraj.SystemTrajectory` | دالة |
| `كونترول_فلاتسيس_سيستراج_سيستيم_تراجيكتوري_ريسبونس` | `control.flatsys.systraj.SystemTrajectory.response` | دالة |
| `كونترول_فلاتسيس_سيستراج_سيستيم_تراجيكتوري_يفال` | `control.flatsys.systraj.SystemTrajectory.eval` | دالة |
| `كونترول_فلاتسيس_لينفلات_لينير_فلات_سيستيم` | `control.flatsys.linflat.LinearFlatSystem` | دالة |
| `كونترول_فلاتسيس_لينفلات_لينير_فلات_سيستيم_اعكس` | `control.flatsys.linflat.LinearFlatSystem.reverse` | دالة |
| `كونترول_فلاتسيس_لينفلات_لينير_فلات_سيستيم_فوروارد` | `control.flatsys.linflat.LinearFlatSystem.forward` | دالة |
| `كونترول_كانونيكال_بدستشور` | `control.canonical.bdschur` | دالة |
| `كونترول_كانونيكال_ريتشابل_فورم` | `control.canonical.reachable_form` | دالة |
| `كونترول_كانونيكال_سيميلاريتي_ترانسفورم` | `control.canonical.similarity_transform` | دالة |
| `كونترول_كانونيكال_كانونيكال_فورم` | `control.canonical.canonical_form` | دالة |
| `كونترول_كانونيكال_مودال_فورم` | `control.canonical.modal_form` | دالة |
| `كونترول_كانونيكال_وبسيرفابل_فورم` | `control.canonical.observable_form` | دالة |
| `كونترول_كترلبلوت_بول_زيرو_سوبلوتس` | `control.ctrlplot.pole_zero_subplots` | دالة |
| `كونترول_كترلبلوت_جلب_بلوت_اكسيس` | `control.ctrlplot.get_plot_axes` | دالة |
| `كونترول_كترلبلوت_ريسيت_رك_بارامس` | `control.ctrlplot.reset_rcParams` | دالة |
| `كونترول_كترلبلوت_سوبتيتل` | `control.ctrlplot.suptitle` | دالة |
| `كونترول_كترلبلوت_كونترول_بلوت` | `control.ctrlplot.ControlPlot` | دالة |
| `كونترول_كترلبلوت_كونترول_بلوت_ريشاب` | `control.ctrlplot.ControlPlot.reshape` | دالة |
| `كونترول_كترلبلوت_كونترول_بلوت_ضبط_بلوت_تيتل` | `control.ctrlplot.ControlPlot.set_plot_title` | دالة |
| `كونترول_كترلوتيل_دب_2_ماج` | `control.ctrlutil.db2mag` | دالة |
| `كونترول_كترلوتيل_ماج_2_دب` | `control.ctrlutil.mag2db` | دالة |
| `كونترول_كترلوتيل_ونوراب` | `control.ctrlutil.unwrap` | دالة |
| `كونترول_كترلوتيل_يسيس` | `control.ctrlutil.issys` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون` | `control.xferfcn.TransferFunction` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_ألحق` | `control.xferfcn.TransferFunction.append` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_بوليس` | `control.xferfcn.TransferFunction.poles` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_دكجين` | `control.xferfcn.TransferFunction.dcgain` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_ريتورن_سيبي_سيجنال_LTI` | `control.xferfcn.TransferFunction.returnScipySignalLTI` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_زيروس` | `control.xferfcn.TransferFunction.zeros` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_عينة` | `control.xferfcn.TransferFunction.sample` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_فريقريسب` | `control.xferfcn.TransferFunction.freqresp` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_فيدباك` | `control.xferfcn.TransferFunction.feedback` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_مينريل` | `control.xferfcn.TransferFunction.minreal` | دالة |
| `كونترول_كسفيرفكن_ترانسفير_فونكتيون_هورنير` | `control.xferfcn.TransferFunction.horner` | دالة |
| `كونترول_كسفيرفكن_تف` | `control.xferfcn.tf` | دالة |
| `كونترول_كسفيرفكن_تفداتا` | `control.xferfcn.tfdata` | دالة |
| `كونترول_كسفيرفكن_زبك` | `control.xferfcn.zpk` | دالة |
| `كونترول_كسفيرفكن_س_2_تف` | `control.xferfcn.ss2tf` | دالة |
| `كونترول_لتي_LTI` | `control.lti.LTI` | دالة |
| `كونترول_لتي_LTI_إلى_تف` | `control.lti.LTI.to_tf` | دالة |
| `كونترول_لتي_LTI_إلى_س` | `control.lti.LTI.to_ss` | دالة |
| `كونترول_لتي_LTI_باندويدث` | `control.lti.LTI.bandwidth` | دالة |
| `كونترول_لتي_LTI_بود_بلوت` | `control.lti.LTI.bode_plot` | دالة |
| `كونترول_لتي_LTI_دامب` | `control.lti.LTI.damp` | دالة |
| `كونترول_لتي_LTI_دكجين` | `control.lti.LTI.dcgain` | دالة |
| `كونترول_لتي_LTI_ستيب_ريسبونس` | `control.lti.LTI.step_response` | دالة |
| `كونترول_لتي_LTI_فريكوينسي_ريسبونس` | `control.lti.LTI.frequency_response` | دالة |
| `كونترول_لتي_LTI_فورسيد_ريسبونس` | `control.lti.LTI.forced_response` | دالة |
| `كونترول_لتي_LTI_فيدباك` | `control.lti.LTI.feedback` | دالة |
| `كونترول_لتي_LTI_نيتشولس_بلوت` | `control.lti.LTI.nichols_plot` | دالة |
| `كونترول_لتي_LTI_نيكويست_بلوت` | `control.lti.LTI.nyquist_plot` | دالة |
| `كونترول_لتي_LTI_يسباسيف` | `control.lti.LTI.ispassive` | دالة |
| `كونترول_لتي_LTI_يمبولس_ريسبونس` | `control.lti.LTI.impulse_response` | دالة |
| `كونترول_لتي_LTI_ينيتيال_ريسبونس` | `control.lti.LTI.initial_response` | دالة |
| `كونترول_لتي_باندويدث` | `control.lti.bandwidth` | دالة |
| `كونترول_لتي_بوليس` | `control.lti.poles` | دالة |
| `كونترول_لتي_دامب` | `control.lti.damp` | دالة |
| `كونترول_لتي_دكجين` | `control.lti.dcgain` | دالة |
| `كونترول_لتي_زيروس` | `control.lti.zeros` | دالة |
| `كونترول_لتي_فريقريسب` | `control.lti.freqresp` | دالة |
| `كونترول_لتي_فريكوينسي_ريسبونس` | `control.lti.frequency_response` | دالة |
| `كونترول_لتي_يفالفر` | `control.lti.evalfr` | دالة |
| `كونترول_ماتلاب_تيميريسب_ستيب` | `control.matlab.timeresp.step` | دالة |
| `كونترول_ماتلاب_تيميريسب_ستيبينفو` | `control.matlab.timeresp.stepinfo` | دالة |
| `كونترول_ماتلاب_تيميريسب_لسيم` | `control.matlab.timeresp.lsim` | دالة |
| `كونترول_ماتلاب_تيميريسب_يمبولس` | `control.matlab.timeresp.impulse` | دالة |
| `كونترول_ماتلاب_تيميريسب_ينيتيال` | `control.matlab.timeresp.initial` | دالة |
| `كونترول_ماتلاب_ورابيرس_بزماب` | `control.matlab.wrappers.pzmap` | دالة |
| `كونترول_ماتلاب_ورابيرس_بود` | `control.matlab.wrappers.bode` | دالة |
| `كونترول_ماتلاب_ورابيرس_دكجين` | `control.matlab.wrappers.dcgain` | دالة |
| `كونترول_ماتلاب_ورابيرس_رلوكوس` | `control.matlab.wrappers.rlocus` | دالة |
| `كونترول_ماتلاب_ورابيرس_كونيكت` | `control.matlab.wrappers.connect` | دالة |
| `كونترول_ماتلاب_ورابيرس_نجريد` | `control.matlab.wrappers.ngrid` | دالة |
| `كونترول_ماتلاب_ورابيرس_نيكويست` | `control.matlab.wrappers.nyquist` | دالة |
| `كونترول_ماتيقن_دار` | `control.mateqn.dare` | دالة |
| `كونترول_ماتيقن_دلياب` | `control.mateqn.dlyap` | دالة |
| `كونترول_ماتيقن_كار` | `control.mateqn.care` | دالة |
| `كونترول_ماتيقن_لياب` | `control.mateqn.lyap` | دالة |
| `كونترول_مارجينس_ديسك_مارجينس` | `control.margins.disk_margins` | دالة |
| `كونترول_مارجينس_ستابيليتي_مارجينس` | `control.margins.stability_margins` | دالة |
| `كونترول_مارجينس_فاس_كروسوفير_فريكوينسيس` | `control.margins.phase_crossover_frequencies` | دالة |
| `كونترول_مارجينس_مارجين` | `control.margins.margin` | دالة |
| `كونترول_موديلسيمب_بالانسيد_ريدوكتيون` | `control.modelsimp.balanced_reduction` | دالة |
| `كونترول_موديلسيمب_ماركوف` | `control.modelsimp.markov` | دالة |
| `كونترول_موديلسيمب_موديل_ريدوكتيون` | `control.modelsimp.model_reduction` | دالة |
| `كونترول_موديلسيمب_مينيمال_ريليزاتيون` | `control.modelsimp.minimal_realization` | دالة |
| `كونترول_موديلسيمب_هانكيل_سينجولار_قيم` | `control.modelsimp.hankel_singular_values` | دالة |
| `كونترول_موديلسيمب_يجينسيس_ريليزاتيون` | `control.modelsimp.eigensys_realization` | دالة |
| `كونترول_وبتيمال_إنشاء_مبك_يوسيستيم` | `control.optimal.create_mpc_iosystem` | دالة |
| `كونترول_وبتيمال_اوتبوت_بولي_كونسترينت` | `control.optimal.output_poly_constraint` | دالة |
| `كونترول_وبتيمال_اوتبوت_مدى_كونسترينت` | `control.optimal.output_range_constraint` | دالة |
| `كونترول_وبتيمال_جاوسيان_ليكيليهود_كوست` | `control.optimal.gaussian_likelihood_cost` | دالة |
| `كونترول_وبتيمال_حالة_بولي_كونسترينت` | `control.optimal.state_poly_constraint` | دالة |
| `كونترول_وبتيمال_حالة_مدى_كونسترينت` | `control.optimal.state_range_constraint` | دالة |
| `كونترول_وبتيمال_ديستوربانك_مدى_كونسترينت` | `control.optimal.disturbance_range_constraint` | دالة |
| `كونترول_وبتيمال_سولف_وبتيمال_تراجيكتوري` | `control.optimal.solve_optimal_trajectory` | دالة |
| `كونترول_وبتيمال_سولف_وبتيمال_يستيمات` | `control.optimal.solve_optimal_estimate` | دالة |
| `كونترول_وبتيمال_كوادراتيك_كوست` | `control.optimal.quadratic_cost` | دالة |
| `كونترول_وبتيمال_وبتيمال_كونترول_بروبليم` | `control.optimal.OptimalControlProblem` | دالة |
| `كونترول_وبتيمال_وبتيمال_كونترول_بروبليم_إنشاء_مبك_يوسيستيم` | `control.optimal.OptimalControlProblem.create_mpc_iosystem` | دالة |
| `كونترول_وبتيمال_وبتيمال_كونترول_بروبليم_كومبوت_تراجيكتوري` | `control.optimal.OptimalControlProblem.compute_trajectory` | دالة |
| `كونترول_وبتيمال_وبتيمال_كونترول_بروبليم_كومبوت_مبك` | `control.optimal.OptimalControlProblem.compute_mpc` | دالة |
| `كونترول_وبتيمال_وبتيمال_كونترول_نتيجة` | `control.optimal.OptimalControlResult` | دالة |
| `كونترول_وبتيمال_وبتيمال_يستيماتيون_بروبليم` | `control.optimal.OptimalEstimationProblem` | دالة |
| `كونترول_وبتيمال_وبتيمال_يستيماتيون_بروبليم_إنشاء_مه_يوسيستيم` | `control.optimal.OptimalEstimationProblem.create_mhe_iosystem` | دالة |
| `كونترول_وبتيمال_وبتيمال_يستيماتيون_بروبليم_كومبوت_يستيمات` | `control.optimal.OptimalEstimationProblem.compute_estimate` | دالة |
| `كونترول_وبتيمال_وبتيمال_يستيماتيون_نتيجة` | `control.optimal.OptimalEstimationResult` | دالة |
| `كونترول_وبتيمال_ينبوت_بولي_كونسترينت` | `control.optimal.input_poly_constraint` | دالة |
| `كونترول_وبتيمال_ينبوت_مدى_كونسترينت` | `control.optimal.input_range_constraint` | دالة |
| `كونترول_يوسيس_تيميباس` | `control.iosys.timebase` | دالة |
| `كونترول_يوسيس_كومون_تيميباس` | `control.iosys.common_timebase` | دالة |
| `كونترول_يوسيس_ناميد_سيجنال` | `control.iosys.NamedSignal` | دالة |
| `كونترول_يوسيس_يسدتيم` | `control.iosys.isdtime` | دالة |
| `كونترول_يوسيس_يسكتيم` | `control.iosys.isctime` | دالة |
| `كونترول_يوسيس_يسيسو` | `control.iosys.issiso` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم` | `control.iosys.InputOutputSystem` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_انسخ` | `control.iosys.InputOutputSystem.copy` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_اوتبوت` | `control.iosys.InputOutputSystem.find_output` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_اوتبوتس` | `control.iosys.InputOutputSystem.find_outputs` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_حالة` | `control.iosys.InputOutputSystem.find_state` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_ستاتيس` | `control.iosys.InputOutputSystem.find_states` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_ينبوت` | `control.iosys.InputOutputSystem.find_input` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_جد_ينبوتس` | `control.iosys.InputOutputSystem.find_inputs` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_حدّث_ناميس` | `control.iosys.InputOutputSystem.update_names` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_ضبط_اوتبوتس` | `control.iosys.InputOutputSystem.set_outputs` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_ضبط_ستاتيس` | `control.iosys.InputOutputSystem.set_states` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_ضبط_ينبوتس` | `control.iosys.InputOutputSystem.set_inputs` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_يسدتيم` | `control.iosys.InputOutputSystem.isdtime` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_يسكتيم` | `control.iosys.InputOutputSystem.isctime` | دالة |
| `كونترول_يوسيس_ينبوت_اوتبوت_سيستيم_يسيسو` | `control.iosys.InputOutputSystem.issiso` | دالة |
| `كونترول_يوسيس_يوسيس_ريبر` | `control.iosys.iosys_repr` | دالة |
