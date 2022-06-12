## CSVの分割

Object定義

    DATA LO_CSV           TYPE REF TO CL_RSDA_CSV_CONVERTER.



Object生成

    CALL METHOD CL_RSDA_CSV_CONVERTER=>CREATE
    *  EXPORTING
    *    I_DELIMITER = C_DEFAULT_DELIMITER    " 項目括り
    *    I_SEPARATOR = C_DEFAULT_SEPARATOR    " 項目区切り
       RECEIVING
         R_R_CONV    = LO_CSV
         .

CSV分割  

    CALL METHOD LO_CSV->CSV_TO_STRUCTURE
      EXPORTING
        I_DATA   = L_STR      " 分割対象の文字列
      IMPORTING
        E_S_DATA = L_ITEMS.   " 分割データ（内部テーブル）


