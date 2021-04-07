### CTAS - CREATE TABLE 테이블명 AS ();

* 테이블을 생성할 때도 서브쿼리 문장을 사용할 수 있다.
* 사본 테이블 생성에 사용한다.

```

--CTAS (사본테이블) PK, FK와 같은 키는 복사하지 않는다.

CREATE TABLE DEPTS AS (SELECT * FROM DEPARTMENTS /*WHERE 1 = 2* (틀만 복사)*/);

WHERE 1 = 2 - 틀만 복사한다.

WHERE 1 = 1 - 값도 모두 복사한다.

```