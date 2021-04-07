### DML

#### DML 문장이 실행되는 경우

* 테이블에 새로운 행을 추가할 때
* 테이블에 있는 기존의 행을 변경할 때
* 테이블로부터 기존의 제거할 때

#### DML의 3가지 구문

* INSERT - 새로운 행을 추가한다.
* UPDATE - 기존 행을 수정한다.
* DELETE - 기존 행을 삭제한다.

#### INSERT - INSERT INTO TABLE VALUES ();

* 각각의 열에 대한 값을 포함하는 새로운 행을 삽입한다.
* 테이블에 있는 열의 DEFAULT 순서로 값을 나열한다.
* INSERT 절에서 열을 선택적으로 나열한다.
* 문자와 날짜 값은 단일 따옴표 내에 둔다.

```
-- 사용자가 지정한 값만 넣는 경우 - INSERT INTO TABLE (COLUMN) VALUES (값);

insert into departments(department_id, department_name, manager_id, location_id)
values (290, '개발자', 200, 1700);

insert into departments(department_name, department_id)
values ('서버관리자', 320);


-- 각각의 열에 대한 모든 값을 넣는 경우 INSERT INTO TABLE (생략 가능) VALUES (값)

insert into departments values(330, '퍼블리셔', 200, 1700);
insert into departments values(340, '데이터분석가', NULL, 1800);

```

#### INSERT - 다른 테이블로부터 행 복사

* 서브쿼리로 INSERT 문장을 작성한다.
* VALUES 절을 사용하지 않는다.
* 서브쿼리의 열 수와 INSERT 절의 열 수가 일치해야 한다.

```
--INSERT INTO TABLE (COLUMN) (서브쿼리)

INSERT INTO MANAGERS (EMPLOYEE_ID, LAST_NAME, EMAIL, JOB_ID, HIRE_DATE)
(SELECT EMPLOYEE_ID, LAST_NAME, EMAIL, JOB_ID, HIRE_DATE 
 FROM EMPLOYEES 
 WHERE JOB_ID = 'FI_ACCOUNT');

```

#### UPDATE - UPDATE TABLE SET (COLUMN = VALUE) WHERE CONDITION

* UPDATE 문장으로 기존의 행을 갱신한다.
* 필요하다면 하나 이상의 행을 갱신할 수 있다.

```
--UPDATE문은 조건절을 반드시 명시한다.

UPDATE EMPS
SET PHONE_NUMBER = '511.123.111', 
    HIRE_DATE = SYSDATE, 
    COMMISSION_PCT = 0.1
WHERE EMPLOYEE_ID = 100;

```

#### UPDATE - 서브쿼리로 다중 열 갱신

```
-- WHERE절 서브쿼리
UPDATE EMPS
SET COMMISSION_PCT = 0.2
WHERE DEPARTMENT_ID = (SELECT DEPARTMENT_ID FROM EMPS WHERE FIRST_NAME = 'Donald');


--SET절 서브쿼리
UPDATE EMPS
SET (DEPARTMENT_ID, MANAGER_ID, COMMISSION_PCT, SALARY, JOB_ID) = 
    (SELECT DEPARTMENT_ID, MANAGER_ID, COMMISSION_PCT, SALARY, JOB_ID 
     FROM EMPLOYEES
     WHERE EMPLOYEE_ID = 103)
WHERE EMPLOYEE_ID = 102;
```

#### DELETE - DELETE FROM TABLE WHERE CONDITION

* DELETE 문장을 사용하여 테이블로부터 기존의 행을 제거할 수 있다.
* 참조 무결성 제약 조건에 주의해야 한다. (삭제하려는 컬럼을 참조하고 있는 테이블이 있다면 삭제 불가)

```

--EMPLOYEES 테이블에서 50번 부서를 참조하여 사용중이므로 삭제 불가
--참조 무결성 제약 조건 위배
SELECT * FROM DEPARTMENTS;


DELETE FROM EMPS
WHERE EMPLOYEE_ID = 105;
```