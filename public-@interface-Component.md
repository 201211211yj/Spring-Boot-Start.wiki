**public @interface Component**  
주석이 달린 클래스가 "컴포넌트"임을 나타냅니다. 이러한 클래스는 주석 기반 구성 및 클래스 경로 검색을 사용할 때 자동 감지의 후보로 간주됩니다.  
다른 클래스 수준 주석은 구성 요소를 식별하는 것으로 간주 될 수 있으며 일반적으로 특수한 구성 요소입니다. (@Repository 주석 또는 AspectJ의 @Aspect 주석.)  


-----


**public @interface Repository**  
어노테이션이있는 클래스는 원래 도메인 기반 설계 (Evans, 2003)에 의해 "개체 콜렉션을 에뮬레이트하는 스토리지, 검색 및 검색 동작을 캡슐화하는 메커니즘"으로 정의 된 "Repository"임을 나타냅니다.
"Data Access Object"와 같은 전통적인 Java EE 패턴을 구현하는 팀도 이 스테레오 타입을 DAO 클래스에 적용 할 수 있지만, 그렇게하기 전에 Data Access Object와 DDD 스타일 repository의 차이점을 이해하도록 주의를 기울여야합니다. 이 주석은 범용 고정 stereotype이며 팀은 의미를 좁히고 적절하게 사용할 수 있습니다.  
이렇게 주석이 달린 클래스는 **PersistenceExceptionTranslationPostProcessor**와 함께 사용될 때 **Spring DataAccessException** 변환에 적합합니다. 주석이 달린 클래스는 tooling, aspects 등을 목적으로 전체 응용 프로그램 아키텍처에서의 역할에 대해서도 명확합니다.  
Spring 2.5부터 이 어노테이션은 @Component의 특정 역할을하여 클래스 경로 스캔을 통해 구현 클래스를 자동 감지 할 수 있습니다.  

* *public class PersistenceExceptionTranslationPostProcessor extends AbstractBeanFactoryAwareAdvisingPostProcessor  
지속적인 예외 변환을 Spring의 @Repository 어노테이션으로 표시된 Bean에 자동으로 적용하여 노출 된 프록시 (기존 AOP 프록시 또는 모든 대상의 인터페이스를 구현하는 새로 생성 된 프록시)에 해당 PersistenceExceptionTranslationAdvisor를 추가하는 Bean 포스트 프로세서.
네이티브 리소스 예외를 Spring의 DataAccessException 계층으로 변환합니다. PersistenceExceptionTranslator 인터페이스를 구현하는 Bean을 자동 감지하며, 이후 후보 예외를 변환하도록 요청됩니다.  
모든 Spring의 적용 가능한 자원 팩토리 (예 : LocalContainerEntityManagerFactoryBean)는 PersistenceExceptionTranslator 인터페이스를 즉시 구현합니다. 결과적으로, 자동 예외 변환을 가능하게하기 위해 일반적으로 필요한 것은 @Repository 어노테이션으로 영향을받는 모든 Bean (예 : Repositories 또는 DAO)을 표시하고 이 포스트 프로세서를 애플리케이션 컨텍스트에서 Bean으로 정의하는 것입니다.*  

* *public abstract class DataAccessException extends NestedRuntimeException  
 Expert One-On-One J2EE 설계 및 개발(책 이름)에서 논의 된 데이터 액세스 예외 계층 구조의 근본. (이 패키지의 동기에 대한 자세한 내용은 해당 책의 9 장을 참조하십시오.)
 이 예외 계층은 사용자 코드가 사용중인 특정 데이터 액세스 API (예 : JDBC)의 세부 정보를 몰라도 발생하는 오류 종류를 찾아서 처리하도록하는 것을 목표로 합니다. 따라서 JDBC가 사용되고 있다는 것을 몰라도 Optimistic Locking 실패에 대응할 수 있습니다.  
 이 클래스는 런타임 예외이므로 오류가 치명적인 것으로 간주되는 경우 (일반적인 경우) 사용자 코드가 클래스 또는 서브 클래스를 잡을 필요가 없습니다.*  


-----


**public @interface Service**  
주석이 달린 클래스는 "Service"이며 원래 DDD(도메인 기반 디자인 (Evans, 2003))에 의해 "캡슐화 된 상태가없는 모델에서 독립된 인터페이스로 제공되는 작업"으로 정의됩니다.  
클래스가 "비즈니스 서비스 외관"(핵심 J2EE 패턴 의미) 또는 이와 유사한 것임을 나타낼 수도 있습니다. 이 주석은 범용 고정 관념이며 개별 팀은 의미를 좁히고 적절하게 사용할 수 있습니다.  
이 주석은 @Component의 전문화 역할을하여 클래스 경로 스캔을 통해 구현 클래스를 자동 감지 할 수 있습니다.  


-----

  
**public @interface Controller**  
주석이 달린 클래스가 "컨트롤러"(예 : 웹 컨트롤러)임을 나타냅니다.  
이 주석은 @Component의 전문화 역할을하여 클래스 경로 스캔을 통해 구현 클래스를 자동 감지 할 수 있습니다. 일반적으로 RequestMapping 주석을 기반으로 어노테이션이있는 핸들러 메소드와 함께 사용됩니다.