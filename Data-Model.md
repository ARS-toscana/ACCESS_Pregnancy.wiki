The ACCESS Pregnancy Algorithm is composed of multiple steps. In each step, one or more datasets are required as input and one or more new datasets are produced as output. This page described the data models of such datasets.


<!--## <a name="main_list"></a> Main datasets-->

<ul>
<li><a href="#D4_pregnancy_outcome">D4_pregnancy_outcome</a></li>
</ul>



<br>
<br>
<br>
<a name="D4_pregnancy_outcome"></a><hr />
<br>
<br>
<br>

### D4_pregnancy_outcome

This dataset collects the presence of 11 different outcomes in pregnancies

**unit of observation**: each row correspond to a pregnancy.


| Variable   name                                         | Description         | Type    | Vocabulary                                                         | Notes |
|---------------------------------------------------------|---------------------|---------|--------------------------------------------------------------------|-------|
| Gestational diabetes                                    | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Pre-eclampsia                                           | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Maternal death                                          | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Fetal growth restriction (maternal)                     | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Stilbirth (maternal)                                    | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Preterm birth (maternal)                                | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Termination of pregnancy for fetal   anomaly (maternal) | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Induced abortion                                        | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Major congenital anomalies                              | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Microencephaly                                          | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |
| Neonatal death (within 28 days of life)                 | name of the outcome | integer | 0 = the outcome is not present; <br> 1 = the outcome is   present  |       |