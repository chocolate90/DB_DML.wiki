### MERGE

* 테이블을 비교해서 존재하면 UPDATE, 존재하지 않으면 INSERT

```

MERGE INTO TARGET ALIAS
USING (병합시킬 테이블의 데이터)
ON (두 테이블의 연결 조건)
WHEN MATCHED THEN (일치할 경우 UPDATE)
WHEN NOT MATCHED THEN (일치하지 않을 경우 INSERT)

MERGE INTO EMPS_IT A
USING (SELECT EMPLOYEE_iD,
              FIRST_NAME,
              LAST_NAME,
              EMAIL,
              PHONE_NUMBER,
              MANAGER_ID,
              DEPARTMENT_ID,
              JOB_ID,
              HIRE_DATE
       FROM EMPLOYEES 
       WHERE JOB_ID = 'IT_PROG') B
ON (A.EMPLOYEE_ID = B.EMPLOYEE_ID)
WHEN MATCHED THEN 
    UPDATE SET 
        A.FIRST_NAME = B.FIRST_NAME,
        A.LAST_NAME = B.LAST_NAME,
        A.EMAIL = B.EMAIL,
        A.PHONE_NUMBER = B.PHONE_NUMBER,
        A.MANAGER_ID = B.MANAGER_ID,
        A.DEPARTMENT_ID = B.DEPARTMENT_ID
WHEN NOT MATCHED THEN
    INSERT (EMPLOYEE_ID,
            FIRST_NAME,
            LAST_NAME,
            EMAIL,
            PHONE_NUMBER,
            MANAGER_ID,
            DEPARTMENT_ID,
            JOB_ID,
            HIRE_DATE)
    VALUES 
        (B.EMPLOYEE_ID,
         B.FIRST_NAME,
         B.LAST_NAME,
         B.EMAIL,
         B.PHONE_NUMBER,
         B.MANAGER_ID,
         B.DEPARTMENT_ID,
         B.JOB_ID,
         B.HIRE_DATE);



MERGE INTO EMPS_IT A
USING (SELECT * FROM EMPLOYEES) B
ON (A.EMPLOYEE_ID = B.EMPLOYEE_ID)
WHEN MATCHED THEN
    UPDATE SET 
        A.EMAIL = B.EMAIL,
        A.PHONE_NUMBER = B.PHONE_NUMBER,
        A.SALARY = B.SALARY,
        A.COMMISSION_PCT = B.COMMISSION_PCT,
        A.MANAGER_ID = B.MANAGER_ID,
        A.DEPARTMENT_ID = B.DEPARTMENT_ID
WHEN NOT MATCHED THEN --모든 컬럼을 넣을 경우 INSERT (생략 가능) VALUES 
    INSERT 
    VALUES (B.EMPLOYEE_ID,
            B.FIRST_NAME,
            B.LAST_NAME,
            B.EMAIL,
            B.PHONE_NUMBER,
            B.HIRE_DATE,
            B.JOB_ID,
            B.SALARY,
            B.COMMISSION_PCT,
            B.MANAGER_ID,
            B.DEPARTMENT_ID);
```