# Spring Security

Spring Security - подфреймворк, внутри фреймворка Spring, который обеспечивает безопасность. Он дает определенный каркас
в рамках которого я могу настроить безопасность по себя. Spring Security предоставляет огромный набор инструментов,
чтобы что то под себя костомизировать.

## подключу звисимость на spring-security:
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
*при запуске программы выдается пароль(для ввода в браузере):
Using default security password: 71a34de6-e5b1-40d4-89fc-7460254f04df
*я просто подключил зависимость на Spring Security а у меня уже доступна такая защита приложения, она без ввода пароля
не пускает меня дальше.

## сделаю страницу users не доступной для пользователей:
### добавлю пакет security, в нем будет подпакет config
*в нем будет класс SecurityConfig он будет помечен @Configuration(говорю Spring - класс конфигурации)
*@EnableWebSecurity-это маркерная аннотация. Это позволяет Spring найти(это @Configuration и @Component ) и автоматически
применить класс к глобальному WebSecurity.Эта аннотация для того, чтобы отключить конфигурацию безопасности веб-приложений
по умолчанию и добавить свою собственную.
*Расширяем класс WebSecurityConfigurerAdapter- позволяет сконфигурировать безопасность моего приложения:
1.Переопределю его метод:
@Override
protected void configure(HttpSecurity http) throws Exception {
        super.configure(http);
}
2.моя задача настроить безопасность при помощи метода configure(), которы я взял у WebSecurityConfigurerAdapter:
http.authorizeRequests()
    .antMatchers("/users/**").authenticated();
*authorizeRequests() позволяет ограничить доступ на основе HttpServletRequest с использованием реализаций RequestMatcher.
*authenticated() ограничивает доступ.(те страница /users будет доступна только для пользователей, которые залогинились).
3.разрешим всем пользователям получать страничку:
http.authorizeRequests()
    .antMatchers("/users/**").permitAll();
*permitAll() разрешить всем

## научусь работать с формой Login.
*в папочке templates создам страничку login.ftl, это будет POST-запрос.
### теперь сделаю контроллер в папочке controllers, класс LoginController помечу @Controller.
*класс LoginController который возвращает страничку(view) login:
@Controller
public class LoginController {
    @GetMapping("/login")
    public String getLoginPage(){
        return "login";
    }
}
*SpringBoot сам поймет, что наш login и есть login.ftl.
### теперь в конфигурауионном классе SecurityConfig говорим, что наша страничка с login находится в /login:
.and() //используется для объединения нескольких конфигураторов Spring Security
.formLogin()
.loginPage("/login");
*браузер даст ошибку - CSRF:
CSRF(Cross-site request forgery) - Межсайтовая подделка запроса.Опаснейшая атака, которая приводит к тому, что хакер может
выполнить на неподготовленном сайте массу различных действий от имени других, зарегистрированных посетителей.
Какие это действия – отправка ли сообщений, перевод денег со счёта на счёт или смена паролей – зависят от сайта, но в
любом случае эта атака входит в образовательный минимум веб-разработчика.CSRF действует по принципу, когда страничка
отдается клиенту, сервер кладет на нее определенный token и с этим токеном отправляется в форму и сервер проверяет
нормальная форма или не нормальная.Token известен только страничке.
*пока отключу проверку CSRF:
http.csrf().disable();
*теперь Spring Security отбрасывает меня обратно на страничку /login, но в запросе изменеия:
localhost/login?error //добавил параметр error
*теперь надо сделать так, что бы это понял пользователь, тк на URL пользователь может не посмотреть
*в LoginController в качестве парметра в метод передам (Authentication authentication,ModelMap modelMap,HttpServletRequest request) и пишем цикл:
if (request.getParameterMap().containsKey("error")){
            modelMap.addAttribute("error", true);
}
*Authentication-объект который хранит данные,грубо говоря, текущей сессии пользователя и добавлю цикл:
if(authentication! = null){
return "redirect:/"; верну его в корень тк он уже зарегестрирован, его нельзя пускать на логин
} //если пользователь уже есть в системе, то при запросе login обратно в корень его отпралю
*в файле login.ftl пишу следующее:
<#if error??> //если параметр error на странице присутствует (??-проверяет есть или нет)
<div class="alert alert-danger" role="alert">Логин или пароль введены неверно</div>
</#if>

## Рассмотрю как взаимодействует наша база со Spring Security(чтобы Spring Security вообще знал откуда ему брать пользователей).
*что нужно для того чтобы идентифицировать пользователя:
1.login
2.password
3.role(роль)
4.state(состоняие)
5.token
### подключусь к БД PostgreSQL
*обычное подключение через IntelliJ IDEA --> Database
*моя задача так описать пользователя, чтобы в рамках этой безопасности, мог как то взаимодействовать с системой:
1.добавлю логин private String login;
2.добавлю пароль private String hashPassword;
3.добавлю роль. в папке model создам enum ролей Role: ADMIN, USER.
4.добалю состояние. папке model создам enum состояний State: ACTIVE, BANNED, DELETED(не удаляет страницу, а просто пишет удален)
*в классе User добвлю мои enum:
1.private Role role;
2.private State state;
*чтобы хранились мои enum в виде String(VARCHAR):
@Enumerated(value = EnumType.STRING)
private Role role;
@Enumerated(value = EnumType.STRING)
private State state;

## рассмотрю регестрацию пользователей в системе
### создам контроллер SignUpController
*в папке forms->в классе UserForm добавлю поля:
private String login;
private String password;
*запрос на регестрацию - POST-запрос(тк отправляю данные):
@PostMapping("/signUp")
    public String signUp(UserForm userForm){
    service.signUp(userForm); //у SignUpService беру реализовнный метод регестрации пользователя и кладу в парметр полученного пользователя
    return "redirect:/login"; //когда пользователь зарегестрирован делаю редирект на вход в систему
    }
*но должен быть и GET-запрос на получения формочки для регестрации:
@GetMapping
public String getSignUpPage(){
   return "/signUp";
}
*делаю инжект на SignUpService:
@Autowired
private SignUpService service;
*в конфигурационном классе SecurityConfig даю доступ всем пользователям на регестрацию:
.antMatchers("/signUp/**").permitAll()
*
### создам еще один слой(папку) приложения/слой сервисов services
services-отвечает за логику приложения, те все что относится к обработке запроса - controllers, все что относится
CRUD в БД - слой repositories, все остальное это слой - services.
*в папке services, будет интерфейс SignUpService
*в нем будет один метод signUp(UserForm userForm)
*создам имплементацию этого интерфейса(SignUpServiceImpl) в которой будет реализация метода
*создам bean этой SignUpServiceImpl, помечу @Component, но есть синоним - @Service(позволяет сразу понять, что это сервис)
*в этот класс заинжечу @Autowired UserRepository
*займусь реализацией метода signUp(UserForm userForm):
1.я хочу брать хэшы-паролей,для этого в классе Application создаю bean на метод:
@Bean
public PasswordEncoder encoder() {
    return new BCryptPasswordEncoder();
}
2.в классе SignUpServiceImpl заинжекчу этот bean:
@Autowired
private PasswordEncoder passwordEncoder;
*я программирую на уровне интерфейсов,чтобы обеспечить минимальную связоность между классами, всегда указываю интерфейс.
3.в методе signUp(UserForm userForm) я захэширую пароль пользователя:
String hashPassword = passwordEncoder.encode(userForm.getPassword());
*переменную называю так же как и в модели
*воспользуюсь интерфейсом passwordEncoder, вызову у него реализованный в Application метод encode()
*передам в качестве параметра пароль из form пользователя: encode(userForm.getPassword())
4.теперь создадам пользователя, который будет регестрироваться:
User user = User.builder()
                .firstName(userForm.getFirstName())
                .lastName(userForm.getLastName())
                .hashPassword(hashPassword)
                .login(userForm.getLogin())
                .role(Role.USER)
                .state(State.ACTIVE)
                .build();
5.воспользуюсь UserRepository, чтобы отправить запрос на сохранения пользователя в БД:
userRepository.save(user);
6.создам еще одну страничку signUp.ftl

## научу БД "дружить" со Spring.
Spring Security должен понимать, что это пароль, а это логин, все это смотреть/сравнивать и тд.
### в папке security сделаю еще один пакет details и в нем создам класс UserDetailsImpl,который имплементирует
интерфейс UserDetails.
UserDetails-адаптер, который моя модель адаптирует к модели Spring Security, отвечает на базовые вопросы,которые задает
Spring Security у себя внутри пользователю, он же не может знать, что мой пароль хранится в виде хэша и тд.
UserDetails-интерфейс, говорит Spring Security, что у нас вообще за пользователь:
1.Включен ли аккаунт:
 @Override
public boolean isEnabled() {
    return false;
}
2.не закончились ли у него права:
@Override
public boolean isCredentialsNonExpired() {
   return false;
}
3.не заблокирован ли аккаунт:
@Override
public boolean isAccountNonLocked() {
  return false;
}
4.что имеет право в системе делать:
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
   String userRole = user.getRole().name();
   SimpleGrantedAuthority authority = new SimpleGrantedAuthority(userRole);
   return Collections.singletonList(authority);//сделал так, что у пользователя всего одна роль
}
те это базовый интерфейс, который со Spring взаимодействует.Адаптирует мою модель к модели Spring.
*создам поле в этом классе:
private User user;
*сделаю для User конструктор:
public UserDetailsImpl(User user) {
  this.user = user;
}
*сделаю для User getter:
public User getUser() {
  return user;
}
UserDetailsImpl-объект User который понимает Spring Security.

## рассмотрю как Spring Security будет доставать пользователя:
*Нужно достать пользователя как то нужно, при этом отдать Spring Security класс UserDetailsImpl
### в папочке details сделаем такой класс UserDetailsServiceImpl помечу его @Service
*этот класс имплементирует интерфейс UserDetailsService у которого есть единственный метод:
UserDetails loadUserByUsername(String s){} //загрузить пользвателя по названию и вернуть его UserDetails.
*Создам в UserRepository:
Optional<User> findOneByLogin(String login); //создали запрос к БД поиск по login
Optional<>-оберточка над null, чтобы мне с null не мучится я использую Optional<>, еще дает доп методы.
*заинжекчу UserRepository в UserDetailsServiceImpl
*реализую метод UserDetails loadUserByUsername(String s){}:
@Override
public UserDetails loadUserByUsername(String login) throws UsernameNotFoundException {
Optional<User> userCandidate = userRepository.findOneByLogin(login); //создал кандидата на поиск
   if (userCandidate.isPresent()){ //если он существует,те не null
     return new UserDetailsImpl(userCandidate.get()); //верну нового пользователя, которого передам в качестве параметра
    } else throw new IllegalArgumentException("User not found");//если нет выброшу ошибку
}
*но можно сделать это покрасивее:
return new
       UserDetailsImpl(userRepository.findOneByLogin(login) //вернуть UserDetailsImpl
       .orElseThrow(IllegalArgumentException::new)); //если не найдет выбросит исключение
*orElseThrow()-метод Optional, если не null вернет значение если null исключение
UserDetails у меня есть(могу загружать пользователя по его имени), у меня есть возможность сохранять пользователя,
соединю это все вместе.

## Spring нужно сказать какой кодер я использую для шифрования и какой UserDetailsService я использую для работы
*в папочке config в классе SecurityConfig переопределю еще один метод:
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
      auth.userDetailsService(userDetailsService).passwordEncoder(passwordEncoder);//сказал и заинжектил beans
}

## Spring должен понять что со страницы приходит login&password:
*он и так это знает
*Spring по названию параметра определяет, что это login&password.
*только в Spring по умолчанию используется userName&password, а у меня login&password
*вот что сделаю:
.usernameParameter("login") //адаптировал userName к login
.defaultSuccessURL("/") //если login прошел успешно,то редирекнет в корень

## в LoginController в качестве парметра в метод передам (Authentication authentication,ModelMap modelMap,HttpServletRequest request) и пишем цикл:
  if (request.getParameterMap().containsKey("error")){
              modelMap.addAttribute("error", true);
  }
  *Authentication-объект который хранит данные,грубо говоря, текущей сессии пользователя и добавлю цикл:
  if(authentication! = null){
  return "redirect:/"; верну его в корень тк он уже зарегестрирован, его нельзя пускать на логин
  } //если пользователь уже есть в системе, то при запросе login обратно в корень его отпралю
*сделаю еще один Controller - ProfileController, который будет этим корнем:
@Controller
public class ProfileController {
    @GetMapping("/")
    public String getProfilePage(Authentication authentication){
      UserDetailsImpl details = (UserDetailsImpl)authentication.getPrincipal();//1

    }
}
*я хочу, чтобы при переходе на / выдавались данные о текущем пользователе, что он такой то существует
1. получил у authentication его details.Пользователь сессии зашел и я забрал у этой сессии пользователя
2. Теперь я хочу передать на страницу firstName, lastName:
@Controller
public class ProfileController {
    @GetMapping("/")
    public String getProfilePage(ModelMap model, Authentication authentication){
      UserDetailsImpl details = (UserDetailsImpl)authentication.getPrincipal();//1
      model.addAttribute("user", details.getUser());
    }
}//таким образом я получу все о пользователе и это неправильно по этому создам еще одну папочку
3. Создам папочку transfer и в нем класс UserDto чтобы отправить пользователя на страничку:
@Data
@AllArgsConstructor
@Builder
public class UserDto {
    private String firstName;
    private String lastName;

    public static UserDto from (User user){
        return UserDto.builder()
                .firstName(user.getFirstName())
                .lastName(user.getLastName())
                .build();
    }
}//преобразовал model в Dto с теми полями, которые мне нужны.
4.и мой Controller будет выглядить так:
@Controller
public class ProfileController {
    @GetMapping("/")
    public String getProfilePage(ModelMap model, Authentication authentication){
      UserDetailsImpl details = (UserDetailsImpl)authentication.getPrincipal();
        UserDto userDto = UserDto.from(details.getUser());
        model.addAttribute("user", userDto);
        return "profile";
    }
}

## добавлю классную штучку
*подключу специальный класс
*создам папочку listener в папочке security
*в ней создам класс AuthenticationEventListener:
@Component
public class AuthenticationEventListener implements ApplicationListener<AbstractAuthenticationEvent> {
   @Override
   public void onApplicationEvent(AbstractAuthenticationEvent authenticationEvent) {
      if (authenticationEvent instanceof InteractiveAuthenticationSuccessEvent) {
         return;
      }
      Authentication authentication = authenticationEvent.getAuthentication();
      String auditMessage = "Login attempt with username: " +
              authentication.getName() + " " +
              authentication.getAuthorities() + " " +
              authentication.getCredentials() + " " +
              authentication.getPrincipal() + " " +
              "\t\tSuccess: " + authentication.isAuthenticated();
      System.out.println(auditMessage);
   }

}//это Component, который следит за событиями моего приложения(когда происходит аутентификация, он все прологирует)

!!!   Не написал ни одного фильтра, ни одной проверки, все за меня сделал Spring Security   !!!
Я не написал ничего такого костомизируемого(то что писали в xml). Я не написал filter аутентификации(проверяет логин
и пароль, что то сравнивает и тд). Я по факту Spring сообщил UserDetailsImpl(как мой пользователь и Spring должны взаимо-
действовать в плане безопасности), я сказал какой UserDetailsServiceImpl как найти пользователя по login, я Spring
сказал какой PasswordEncoder я использую и какой URL отвесает на login-page.

## поработаю с выходом
*когда нажимаю выход происходит logout URL = http://localhost/login?logout
*его за нас сделал Spring
*те это уже по умалчанию зарезрвированный Spring-запрос под выход из системы

Таким образом можно навесить базовую безопасность на любое приложение MVC модели с помощью Spring Security.ТЕ я использую
стандартные UserDetails, UserDetailsService, стандартный PasswordEncoder, Spring мне предоставляет объект Authentication
с которого можно пользователя вытащить и положить на страничку. И все! Мне не нужно отслеживать сессии,куки Spring за
меня это все делает(это у него все под капотом уже есть).

!!! есть проблема: мое приложение не запоминает кто работал в системе, нужно научить сервер хранить сессию пользователя !!!
## сделаю так чтобы приложение понимало кто зашел после удаления куки и всего остального
*для этого у Spring Security есть очень интересная конфигурация:
.rememberMe() //конфигурация запомнить меня
      .rememberMeParameter("remember-me");//какой параметр отвечает за запомнить меня("remember-me" - отправлялся с формы)
      .tokenRepository();//предоставляем хранилеще в котором все эти токены будут содержаться
      //токен-идентифицирует сессию пользователя(запоминает кто зашел)
### самый простой способ это сделать:
*создам bean:
@Bean
public PersistentTokenRepository tokenRepository(){ //в качестве параметра уйдет в .tokenRepository()
     JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
     tokenRepository.setDataSource(dataSource); //ему нужно передать информацию с какой БД ему вообще связываться
     return tokenRepository;//и возвращаем tokenRepository
}
*заинжекчу DataSource через @Autowired, и добавлю @Qualifier("dataSource")
TokenRepository-уже готовая штука в Spring Boot, которая взаимодействует с таблицей, которая хранит информацию залогиненых
пользователей
*Создам эту таблицу:
1. в папочке resources, создам файл data.sql
data.sql-файл который будет создавать таблицу для хранения данных зарегестрированных пользователей
2.в нем будет такой запрос:
CREATE TABLE IF NOT EXISTS persistent_logins ( //если не создана, то создать
  username  VARCHAR(64) NOT NULL,
  series    VARCHAR(64) NOT NULL,
  token     VARCHAR(64) NOT NULL,
  last_used TIMESTAMP   NOT NULL,
  PRIMARY KEY (series)
);
3.именно к этому файлу будет подключаться tokenRepository.Будет запускаться всегда при запуске всего приложения(будет создавать таблицу)
4.при запуске появится новая таблица persistent_logins

!!! Есть неюольшая проблема - наш список пользователей может смотреть любой пользователь !!!
## рассмотрю разбиение по ролям
### хочу чтобы к этой страничке имел доступ только ADMIN
*в Security Config напишу:
.antMatchers("/users/**").hasAuthority("ADMIN")
*сделаю одного пользователя админом

Итог: я разобрал как навесить безопасность,как правильно обеспечить регестрацию пользователя и вход в систему,как
правильно сохранить пользователя, как разграничить роли,как настроить remember-me.
