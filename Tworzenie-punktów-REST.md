Utwórzmy teraz pierwszy endpoint. Będzie on wyglądał następująco.

`@Controller
@RequestMapping("/orders/readOrders")
public class ReadOrdersEndpoint {

    @Autowired
    OrderController orderController;

    @RequestMapping(method = RequestMethod.POST)
    public @ResponseBody
    List<Order> read(@RequestBody Map<String, String> query) throws OperationNotSupportedException, JsonProcessingException {
        return orderController.getOrder(query);
    }
}` 

Rozłóżmy to na czynniki pierwsze. 
@Controller - adnotacja mówiąca Springowi że jest to kontroler webowy. 
@RequestMapping("/orders/readOrders") - mapujemy dostęp do tego kontrolera po ścieżką /orders/readOrders. W naszym przypadku pełna ścieżka będzie wyglądała tak `localhost:8080/orders/readOrders`
@Autowired - dodatkowa adnotacja pozwalająca na korzystanie z klasy OrderController. 
@RequestMapping(method = RequestMethod.POST) - teraz mapujemy metody HTTP, w tym przypadku metodę POST do danej funkcji read()
@ResponseBody - deklarujemy co zostanie zwrócone w odpowiedzi, w tym przypadku będzie to lista obiektów Order zmapowana do formatu JSON
@RequestBody Map<String, String> query - mapujemy ciało żądania z JSON do postaci Mapy stringa do stringa. 

Przejdźmy teraz do funkcji orderController.getOrder(query);
 `public List<Order> getOrder(Map<String, String> query){`
        `return findObjects(Order.class, getPredicateProvider(query));`
    `}`
Używamy tutaj kolejnych metod z klasy HibernateController: `findObjects`oraz HibernateOrderController: `getPredictateProvider`

`    private BiFunction<CriteriaBuilder, Root<Order>, Predicate> getPredicateProvider(Map<String, String> query ){`

        `return (cb, root) -> {`
            `List<Predicate> predicates = query.entrySet()`
                    `.stream()`
                    `.map(entry -> createEqualPredicate(entry.getKey(), entry.getValue(), cb, root))`
                    `.collect(Collectors.toList());`

            `return cb.and(predicates.toArray(new Predicate[predicates.size()]));`
        `};`
    `}`
Przekazujemy mapę aby utworzyć z niej funkcję potrzebą do utworzenia obiektu Criteria, potrzebnego z kolei do funkcji findObjects. Samo ciało funkcji jest czysto Javowe więc nie będę go omawiał dokładnie. Ważna w tym wszystkim jest linijka `cb.and(predicates.toArray(new Predicate[predicates.size()]))` . `cb` to CriteriaBuilder to właśnie on jest odpowiedzialny za zbudowanie zapytania do bazy danych. Predictates to warunki które obiekt musi spełniać aby został wybrany. Tym samym funkcja `createEqualPredicate(entry.getKey(), entry.getValue(), cb, root)` tworzy nam Predictate mówiący że pole `entry.getKey()` ma być równe `entry.getValue()`.  

Przejdźmy teraz do funkcji `findObjects`
`protected <T> List<T> findObjects(Class<T> clazz, BiFunction<CriteriaBuilder, Root<T>, Predicate> predicateProvider){`
        `Session session = sessionFactory.openSession();`

        `CriteriaBuilder cb = session.getCriteriaBuilder();`
        `CriteriaQuery<T> criteriaQuery = cb.createQuery(clazz);`
        `Root<T> root = criteriaQuery.from(clazz);`

        `Query<T> query = session.createQuery(criteriaQuery.select(root).where(predicateProvider.apply(cb, root)));`

        `List<T> results = query.getResultList();`
        `session.close();`

        `return results;`
    `}`
Tu z kolei dzieje się cała magia. Tworzymy CriteriaBuilder poprzez session. criteriaQuery  i root to klasy pomocnicze. Muszą tu być żebyśmy mogli skorzystać z odpowiednich funkcji. 
`Query<T> query = session.createQuery(criteriaQuery.select(root).where(predicateProvider.apply(cb, root)));`
W tym miejscu zbieramy wszystko do kupy żeby stworzyć zapytanie do bazy. `session.createQuery` tworzy zapytanie jak nazwa wskazuje zapytanie do bazy danych. Do tego zapytania przekazujemy kryteria mapowane przez criteriaQuery.
.select(root) - elementu jakiej klasy szukamy 
.where(predicateProvider.apply(cb, root)) - jakie są warunki. W tym właśnie miejscu wywołujemy zwróconą przez getPredicateProvider. 
query.getResultList() - zbieramy wyniki zapytania do listy
`session.close();`
`return results;` - zamykamy sesje i zwracamy liste. 