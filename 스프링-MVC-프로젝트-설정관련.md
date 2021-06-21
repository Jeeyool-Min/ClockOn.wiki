생성 프로젝트명 : clockOn
패키지명 : com.clockOn.controller / com.clockOn. OOOO 등
Spring Legacy Project로 생성하는 프로젝트는 스프링의 버전이 3.x고 JDK환경 역시 1.6이기 때문에 변경이 필요

# <pom.xml>
// 스프링의 버전을 (5버전으로)변경하는 부분
<properties>
	<java-version>1.6</java-version>
	<org.springframework-version>5.0.7.RELEASE</org.springframework-version>
	<org.aspectj-version>1.6.10</org.aspectj-version>
	<org.slf4j-version>1.6.6</org.slf4j-version>
</properties> 

* 스프링 5.x 버전을 이용한다면 JDK 1.8을 사용하는것이 가장 베스트!!!
// JDK 버전을 (1.8버전으로) 변경하는 부분
<plugin>
           <groupId>org.apache.maven.plugins</groupId>
           <artifactId>maven-compiler-plugin</artifactId>
           <version>2.5.1</version>
           <configuration>
                <source>1.8</source>
                <target>1.8</target>
                <compilerArgument>-Xlint:all</compilerArgument>
                <showWarnings>true</showWarnings>
                <showDeprecation>true</showDeprecation>
           </configuration>
</plugin>

- 이후 프로젝트를 선택한 상태에서 우클릭 Maven > Update Project를 실행한다. (pom.xml에서 설정한 것을 프로젝트에 제대로 반영시키기 위함)

