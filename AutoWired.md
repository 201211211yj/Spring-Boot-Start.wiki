# public @interface Autowired


-----


**Autowired Constructors**  
지정된 Bean 클래스의 생성자 중 하나만 required () 속성을 true로 설정하여 이 주석을 선언 할 수 있으며 이는 Spring Bean으로 사용될 때 Autowiring되도록 생성자를 나타냅니다. 또한 required 속성이 true로 설정되면 단일 생성자에만 @Autowired로 주석이 달릴 수 있습니다. 필요하지 않은 여러 생성자가 주석을 선언하면 Autowire의 후보로 간주됩니다. Spring 컨테이너에서 **Bean을 일치시켜 충족시킬 수있는 가장 많은 종속성을 가진 생성자**가 선택됩니다. **만족할 수있는 후보가 없으면 기본 / 기본 생성자 (있는 경우)**가 사용됩니다. 마찬가지로 클래스가 여러 생성자를 선언하지만 **@Autowired로 주석이없는 경우 기본 / 기본 생성자 (있는 경우)가** 사용됩니다. 클래스가 단일 생성자를 시작으로 선언하는 경우 주석을 달지 않아도 항상 사용됩니다. 주석이 달린 생성자는 public일 필요는 없습니다.


-----


**Autowired Fields**  
구성 메소드가 호출되기 전에 Bean을 생성 한 직후에 필드가 주입됩니다. 이러한 구성 필드는 public일 필요는 없습니다.


-----


**Autowired Methods**  
구성 메소드는 임의의 이름과 여러 개의 인수를 가질 수 있습니다. 이러한 각 인수는 Spring 컨테이너에서 일치하는 Bean으로 자동 연결됩니다. Bean Property Setter 메소드는 사실상 일반적인 config 메소드의 특별한 경우입니다. 이러한 구성 방법은 public일 필요는 없습니다.


-----


**Autowired Parameters**  
@Autowired는 Spring Framework 5.0 이후 개별 메소드 또는 생성자 매개 변수에 기술적으로 선언 될 수 있지만 프레임 워크의 대부분은 이러한 선언을 무시합니다. Autowiring되는 매개 변수를 적극적으로 지원하는 핵심 Spring Framework의 유일한 부분은 spring-test 모듈의 JUnit Jupiter 지원입니다 (자세한 내용은 TestContext 프레임 워크 참조 문서 참조).


-----


**Multiple Arguments and 'required' Semantics**  
다중 인수 생성자 또는 메소드의 경우 required () 속성이 모든 인수에 적용 가능합니다. 개별 매개 변수는 Java-8 스타일 선택 사항으로 선언 될 수 있으며, Spring Framework 5.0에서 Kotlin의 @Nullable 또는 null이 아닌 매개 변수 유형으로 선언되어 'required'를 대체합니다.


-----


**Autowiring Arrays, Collections, and Maps**  
Array, Collection 또는 Map이 종속된 유형의 경우 컨테이너는 선언 된 값 유형과 일치하는 모든 Bean을 자동 연결합니다. 이러한 목적으로 Map의 Key는 String 유형으로 선언되어야하며 해당 Bean의 이름으로 해석됩니다. 이러한 컨테이너로 제공된 컬렉션은 대상 구성 요소의 **Ordered** 및 **@Order **값을 고려하여 따르며, 그렇지 않은 경우 컨테이너에 등록 된 순서를 따릅니다. 또는 단일 일치 대상 Bean이 일반적으로 유형이 지정된 콜렉션 또는 맵 자체 일 수도 있습니다.
  
* *public interface Ordered  
Ordered는 Collection과 같이 순서를 정해야하는 객체로 구현할 수있는 인터페이스입니다.  
실제 순서는 우선 순위가 높은 것으로 해석 될 수 있으며, 가장 낮은 우선 순위 **값**을 가진 첫 번째 오브젝트가 **가장 높은 우선 순위**를 갖습니다.  
이 인터페이스에는 PriorityOrdered의 우선 순위 표식도 있습니다. PriorityOrdered 객체가 일반 순서형 객체를 기준으로 정렬되는 방법에 대한 자세한 내용은 Javadoc for PriorityOrdered를 참조하십시오.  
정렬되지 않은 객체의 정렬 의미에 대한 자세한 내용은 Javadoc for OrderComparator를 참조하십시오.*
  
* *public @interface Order  
value ()는 선택 사항이며 Ordered 인터페이스에 정의 된 순서 값을 나타냅니다. **값이 낮을수록 우선 순위가 높습니다. 기본값은 Ordered.LOWEST_PRECEDENCE이며, 가장 낮은 우선 순위를 나타냅니다 (지정된 다른 순서 값으로).**  
참고 : Spring 4.0부터, 어노테이션 기반 순서는 대상 컴포넌트의 순서 값이 고려되는 콜렉션 주입 (대상 클래스 또는 @Bean 메소드)에서 스프링의 많은 컴포넌트에 대해 지원됩니다. 이러한 순서 값은 주입 지점의 우선 순위에 영향을 줄 수 있지만 종속성 관계 및 @DependsOn 선언 (런타임 결정 종속성 그래프에 영향을 미침)에 의해 결정되는 직교 문제인 단일 시작 순서에는 영향을 미치지 않습니다.  
Spring 4.1부터 표준의 Priority어노테이션을 주문 시나리오에서 이 어노테이션의 drop-in의 대체로 사용할 수 있습니다. 단일 요소를 선택해야하는 경우 @Priority에 추가 시맨틱이있을 수 있습니다 (AnnotationAwareOrderComparator.getPriority (java.lang.Object) 참조).  
대안으로, 순서 값은 Ordered 인터페이스를 통해 인스턴스별로 결정될 수 있으며, 특정 클래스에 부착 된 하드 코딩 된 값 대신 configuration으로 결정된 인스턴스 값을 허용합니다.  
비 순차적 오브젝트의 정렬 시맨틱에 대한 세부 사항은 OrderComparator에 대한 javadoc을 참조하십시오. *


-----


**Not supported in BeanPostProcessor or BeanFactoryPostProcessor**  
실제 주입은 BeanPostProcessor를 통해 수행되므로 @Autowired를 사용하여 **BeanPostProcessor** 또는 **BeanFactoryPostProcessor** 유형에 참조를 주입 할 수 없습니다.  
AutowiredAnnotationBeanPostProcessor 클래스에 대한 javadoc을 참조하십시오 (기본적으로 이 주석의 존재 여부를 확인 합니다).  