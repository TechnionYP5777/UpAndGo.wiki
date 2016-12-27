This template is used for the parsed data from the REPFILE.

It contains all courses information provided from UG website.


```xml
<courses>
    <course id="123456" name="מבוא לחתולים" points="3">
        <teacherInCharge name="הלו קיטי" title="פרופ"/>
        <exams>
            <moedA day="29" month="06" year="16" time="9:00"/>
            <moedB day="12" month="09" year="16" time="9:00"/>
        </exams>
        <lecture>
            <lesson building="בית הסטודנט" day="א" roomNumber="3" timeEnd="14:30" timeStart="12:30"/>
            <lesson building="בית הסטודנט" day="ב" roomNumber="3" timeEnd="14:30" timeStart="12:30"/>
            <lecturer name="טולוז" title="פרופ"/>
            <tutorials>
                <tutorial group="11">
                    <lesson building="אולמן" day="ד" roomNumber="407" timeEnd="13:30" timeStart="12:30"/>
                    <lesson building="אולמן" day="ה" roomNumber="407" timeEnd="13:30" timeStart="12:30"/>
                    <assistant name="א.ב.יהושוע" title="מר"/>
                </tutorial>
                <tutorial group="12">
                    <lesson building="טאוב" day="ד" roomNumber="4" timeEnd="13:30" timeStart="11:30"/>
                    <assistant name="פלפלת" title="גב"/>
                </tutorial>
                <tutorial group="13">
                    <lesson building="מאייר" day="א" roomNumber="4" timeEnd="17:30" timeStart="16:30"/>
                    <assistant name="ג.יפית" title="גב"/>
                </tutorial>
            </tutorials>
        </lecture>
        <lecture>
            <lesson building="גן אקולוגי" day="ג" roomNumber="" timeEnd="14:30" timeStart="10:30"/>
            <lecturer name="תומס אומאלי" title="דר"/>
            <tutorials>
                <tutorial group="21">
                    <lesson building="טאוב" day="ה" roomNumber="5" timeEnd="14:30" timeStart="12:30"/>
                    <assistant name="קו" title="מר"/>
                </tutorial>
            </tutorials>
        </lecture>
        <notes>
            <note>מיאו מיאו</note>
            <note>בלה בלה בלה</note>
            <note>קב-81 עבור הבינלאומי בלבד</note>
    </course>
</courses>
```