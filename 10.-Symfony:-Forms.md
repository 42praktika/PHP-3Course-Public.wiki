# HTML-формы в Symfony
Компонент Form позволяет создавать и обрабатывать формы. Компонент позволяет удобно обрабатывать данные, полученные от пользователя как через POST от традиционной HTML-формы, так и от API

## Установка
```
composer require symfony/form
```

## Настройка 
Формы в Symfony инкапсулированы в объекты, которые следует создавать используя фабрику форм:

```PHP
use Symfony\Component\Form\Forms;

$formFactory = Forms::createFormFactory();
```

Фабрика позволяет создавать базовые формы, но не решает некоторые важные вопросы, которые компонент делегирует другим модулям Symfony:
* Обработка запроса, включая загрузку файлов
* Защита от сетевых атак (конкретно CSRF)
* Шаблонизация - взаимодействие со слоем шаблонизации, который позволяет повторно использовать фрагменты HTML при рендеринге форм
* Локализация - поддержка перевода строк в зависимости от языка сайта (сообщений об ошибках, подписей у полей ввода и т.д.)
* Валидация - интеграция с библиотекой валидации для выдачи сообщени об ошибках если отправленные пользователем данные невалидны

### Обработка запросов
Для обработки запросов используется метод handleRequest. По умолчанию, используется встроенный NativeRequestHandler, который собирает данные из суперглобальных массивов. 
Если нужна обработка объекта класса Request (из компонента HttpFoundation), нужно подключить к фабрике соответствующее расширение:

```PHP
use Symfony\Component\Form\Extension\HttpFoundation\HttpFoundationExtension;
use Symfony\Component\Form\Forms;

$formFactory = Forms::createFormFactoryBuilder()
    ->addExtension(new HttpFoundationExtension())
    ->getFormFactory();

//...

$form->handleRequest($request);
```

### Защита от CSRF
CSRF (cross-site request forgery, межсайтовая подделка запроса) - вид сетевой атаки, использующий чаще всего поддельные сайты, симулирующие для настоящего сайта действия пользователя для своих целей. Защита от таких атак - важная задача веб-разработки. Компонент Form не решает эту задачу самостоятельно, но может интегрироваться с модулем security-csrf специально предназначенным для этой цели:

```
composer require symfony/security-csrf
```

Для использования с формами нужно настроить и подключить расширение:

```PHP
use Symfony\Component\Form\Extension\Csrf\CsrfExtension;
use Symfony\Component\Form\Forms;
use Symfony\Component\HttpFoundation\RequestStack;
use Symfony\Component\Security\Csrf\CsrfTokenManager;
use Symfony\Component\Security\Csrf\TokenGenerator\UriSafeTokenGenerator;
use Symfony\Component\Security\Csrf\TokenStorage\SessionTokenStorage;

// creates a RequestStack object using the current request
$requestStack = new RequestStack();
$requestStack->push($request);

$csrfGenerator = new UriSafeTokenGenerator();
$csrfStorage = new SessionTokenStorage($requestStack);
$csrfManager = new CsrfTokenManager($csrfGenerator, $csrfStorage);

$formFactory = Forms::createFormFactoryBuilder()
    // ...
    ->addExtension(new CsrfExtension($csrfManager))
    ->getFormFactory();
```

Расширение автоматически создаёт для формы hidden-поле _token, которое автоматически генерируется CSRF генератором и валидируется при проверке формы
Можно для конкретной формы отключить CSRF защиту для конкретной формы при помощи опции csrf_protection

```PHP
use Symfony\Component\Form\Extension\Core\Type\FormType;

$form = $formFactory->createBuilder(FormType::class, null, ['csrf_protection' => false])
    ->getForm();
```

### Шаблонизация (Twig)

Помимо модуля Twig нужно дополнительно установить 

```
composer require symfony/twig-bridge
```

TwigBridge добавляет несколько специальных функций, позволяющих рендерить участки HTML, сообщения об ошибках, подписи и справку для каждого поля и т.д.
Symfony может облегчить подключение шаблонизатора, без использования функционала фреймворка будет немного сложнее:

```PHP
use Symfony\Bridge\Twig\Extension\FormExtension;
use Symfony\Bridge\Twig\Form\TwigRendererEngine;
use Symfony\Component\Form\FormRenderer;
use Symfony\Component\Form\Forms;
use Twig\Environment;
use Twig\Loader\FilesystemLoader;
use Twig\RuntimeLoader\FactoryRuntimeLoader;

// шаблон по умолчанию
// установлен TwigBridge
$defaultFormTheme = 'form_div_layout.html.twig';

$vendorDirectory = realpath(__DIR__.'/../vendor');
// путь к библиотеке TwigBridge, чтобы Twig мог найти шаблон
// form_div_layout.html.twig
$appVariableReflection = new \ReflectionClass('\Symfony\Bridge\Twig\AppVariable');
$vendorTwigBridgeDirectory = dirname($appVariableReflection->getFileName());
// путь к остальным шаблонам
$viewsDirectory = realpath(__DIR__.'/../views');

$twig = new Environment(new FilesystemLoader([
    $viewsDirectory,
    $vendorTwigBridgeDirectory.'/Resources/views/Form',
]));
$formEngine = new TwigRendererEngine([$defaultFormTheme], $twig);
$twig->addRuntimeLoader(new FactoryRuntimeLoader([
    FormRenderer::class => function () use ($formEngine, $csrfManager) {
        return new FormRenderer($formEngine, $csrfManager);
    },
]));

// ... про CSRF выше

// добавим к Twig расширение для работы с Form
$twig->addExtension(new FormExtension());

// инициализируем фабрику
$formFactory = Forms::createFormFactoryBuilder()
    // ...
    ->getFormFactory();
```

### Локализация
Если мы используем один из шаблонов формы по умолчанию (например, form_div_layout.html.twig), можно увидеть, что там используется фильтр Twig под названием trans, отвечающий за перевод записей, ошибок, элементов выпадающих списков и других текстов.
Чтобы добавить этот фильтр, нужно или воспользоваться дополнением Symfony Translation или добавить фильтр самостоятельно, создав своё расширение для Twig.

```
composer require symfony/translation symfony/config
```

```PHP
use Symfony\Bridge\Twig\Extension\TranslationExtension;
use Symfony\Component\Form\Forms;
use Symfony\Component\Translation\Loader\XliffFileLoader;
use Symfony\Component\Translation\Translator;

// creates the Translator
$translator = new Translator('en');
// somehow load some translations into it
$translator->addLoader('xlf', new XliffFileLoader());
$translator->addResource(
    'xlf',
    __DIR__.'/path/to/translations/messages.en.xlf',
    'en'
);

// adds the TranslationExtension (it gives us trans filter)
$twig->addExtension(new TranslationExtension($translator));

$formFactory = Forms::createFormFactoryBuilder()
    // ...
    ->getFormFactory();
```

### Валидация

Для валидации будем использовать компонент Validator, который мы уже рассматривали [[ранее | Symfony_Validator]]. К компоненту Form прилагается расширение ValidatorExtension которое автоматически применяет к данным валидацию. После этого ошибки валидации автоматически будут привязываться к соответствующим полям на форме и рендериться. Пример интеграции с валидатором:

```PHP
use Symfony\Component\Form\Extension\Validator\ValidatorExtension;
use Symfony\Component\Form\Forms;
use Symfony\Component\Validator\Validation;

$vendorDirectory = realpath(__DIR__.'/../vendor');
$vendorFormDirectory = $vendorDirectory.'/symfony/form';
$vendorValidatorDirectory = $vendorDirectory.'/symfony/validator';

// получаем компонент валидатора любым способом с нужными параметрами
$validator = Validation::createValidator();

// есть встроенный переводчик для ошибок ядра
$translator->addResource(
    'xlf',
    $vendorFormDirectory.'/Resources/translations/validators.en.xlf',
    'en',
    'validators'
);
$translator->addResource(
    'xlf',
    $vendorValidatorDirectory.'/Resources/translations/validators.en.xlf',
    'en',
    'validators'
);

$formFactory = Forms::createFormFactoryBuilder()
    // ...
    ->addExtension(new ValidatorExtension($validator))
    ->getFormFactory();
```

Фабрика форм нужна всего одна на всё приложение, её мы будем использовать для создания всех форм. Разумно задать какую-то единую точку, из которой будем получать объект фабрики. Если мы используем фабрику форм в Symfony, можно воспользоваться сервисом form.factory, который можно подключить через autowiring (FormFactoryInterface) или вызовом метода абстрактного контроллера createFormBuilder() который получает фабрику и вызывает для неё createBuilder().

## Создание простой формы

Для создания формы мы должны использовать FormBuilder 
На примере Symfony:

```PHP
namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\Extension\Core\Type\DateType;

class TaskController extends AbstractController
{
    public function new(Request $request)
    {
        $form = $this->createFormBuilder()
            ->add('task', TextType::class)
            ->add('dueDate', DateType::class)
            ->getForm();

        return $this->render('task/new.html.twig', [
            'form' => $form->createView(),
        ]);
    }
}
```

как видно, мы просто добавляем поля с их описанием через метод add(). Первый аргумент - название поля, второе - полное название класса. В компоненте Form есть множество [типов полей](https://symfony.com/doc/current/reference/forms/types.html)

### Задание значений по умолчанию
Иногда в форме нужно задать значение-подсказку (или возможно мы задаём форму редактирования данных). Для задания заранее заполненных значений можно передать специальный массив:

```PHP
namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\Extension\Core\Type\DateType;

class DefaultController extends AbstractController
{
    public function new(Request $request)
    {
        $defaults = [
            'dueDate' => new \DateTime('tomorrow'),
        ];

        $form = $this->createFormBuilder($defaults)
            ->add('task', TextType::class)
            ->add('dueDate', DateType::class)
            ->getForm();

        // ...
    }
}

```

### Рендеринг формы
Для того, чтобы отрендерить форму нужно передать в шаблон специальный объект view (в примере выше получаем его из метода createView()), а внутри шаблона - использовать функции из специального набора

```TWIG
{{ form_start(form) }}
    {{ form_widget(form) }}

    <input type="submit"/>
{{ form_end(form) }}

```

form_widget(form) рендерит все поля формы с их подписями и сообщениями об ошибках (если такие есть). Удобно, но не очень красиво, обычно всё же каждое поле рендерят отдельно, это позволяет гибко настроить, как форма будет выглядеть, позже мы рассмотрим, как это сделать.

### Изменение метода и Action для формы
Вторым аргументом в createBuilder (или createFormBuilder в контроллере) можно передать массив параметров, в числе которых можно поменять метод (по умолчанию - POST) и урл для отправки формы (по умолчанию, используется тот же маршрут, что и для отображения формы, но с POST вместо GET)
```PHP
 $formBuilder = $this->createFormBuilder(null, [
            'action' => '/search',
            'method' => 'GET',
        ]);

```

### Обработка введённых данных
Для обработки ввода пользователя в форму, следует воспользоваться методом handleRequest():

```PHP
namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Form\Extension\Core\Type\DateType;
use Symfony\Component\Form\Extension\Core\Type\TextType;

class TaskController extends AbstractController
{
    public function new(Request $request)
    {
        $form = $this->createFormBuilder()
            ->add('task', TextType::class)
            ->add('dueDate', DateType::class)
            ->getForm();

        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            $data = $form->getData();

            // ... делаем что-то с данными, например, сохраняем в базу

            return $this->redirectToRoute('task_success');
        }

        // ...
    }
}
```

createView должен быть вызван после handleRequest, иначе не будут учтены, например, ошибки валидации.

Порядок работы с формами получается такой:
1. Если пользователь зашёл на страницу впервые (методом GET) создаём форму и рендерим
Если зашёл методом POST - обрабатываем отправленные с формы данные
2. Если в форме были ошибки, перерендерить форму с учётом ошибок
3. Если в форме всё верно - выполнить нужные действия и перенаправить на другую страницу. 
Вручную нам не надо разбираться, была ли отправлена форма, просто передаём запрос в handleRequest.

### Валидация формы

Самый простой способ задать правила валидации - передать ограничения для валидатора при создании каждого поля:

```PHP
namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Validator\Constraints\NotBlank;
use Symfony\Component\Validator\Constraints\Type;
use Symfony\Component\Form\Extension\Core\Type\DateType;
use Symfony\Component\Form\Extension\Core\Type\TextType;

class DefaultController extends AbstractController
{
    public function new(Request $request)
    {
        $form = $this->createFormBuilder()
            ->add('task', TextType::class, [
                'constraints' => new NotBlank(),
            ])
            ->add('dueDate', DateType::class, [
                'constraints' => [
                    new NotBlank(),
                    new Type(\DateTime::class),
                ],
            ])
            ->getForm();
        // ...
    }
}
```

Ограничения будут автоматически применены при привязке формы и в случае ошибки валидации - ошибки будут отображены автоматически. 

### Получение ошибок формы
Если нам зачем-то нужно получить список ошибок внутри кода, можно воспользоваться методом getErrors(), возвращаюшим FormErrorIterator:

```PHP
// получаем итератор с ошибками уровня всей формы
$errors = $form->getErrors();

// получаем итератор с ошибками поля firstName
$errors = $form['firstName']->getErrors();

// список ошибок формы в плоской структуре. Можно использовать метод getOrigin() чтобы узнать, что именно вызвало ошибку
$errors = $form->getErrors(true);

// итератор в древовидной структуре
$errors = $form->getErrors(true, false);
```

## Настраиваемый рендеринг формы
Есть несколько способов настройки рендеринга формы. Рассмотрим сначала, как настраивать рендеринг каждого поля отдельно.

### Функции Twig для рендеринга формы 
Функция form позволяет отрендерить форму целиком со всеми полями, подписями и ошибками:
```TWIG
{{ form(form) }}
```

Следующим шагом будет использование функций form_start(), form_end(), form_errors(), form_row() для рендеринга отдельных частей формы, которые можно обернуть в нужные html-теги:

```TWIG
{{ form_start(form) }}
    <div class="my-custom-class-for-errors">
        {{ form_errors(form) }}
    </div>

    <div class="row">
        <div class="col">
            {{ form_row(form.task) }}
        </div>
        <div class="col" id="some-custom-id">
            {{ form_row(form.dueDate) }}
        </div>
    </div>
{{ form_end(form) }}
```

form_row() выводит полное содержимое, включая подпись, сообщение об ошибке, html-элементы и сообщения об ошибке. Всё это может быть выведено по отдельности, используя следующие элементы:
* form_label() - подпись
* form_errors() - ошибки 
* form_widget() - поле ввода
* form_help() - справочное сообщение

с этими функциями у нас есть полный контроль над отображением формы:

```TWIG
<div class="form-control">
    <i class="fa fa-calendar"></i> {{ form_label(form.dueDate) }}
    {{ form_widget(form.dueDate) }}

    <small>{{ form_help(form.dueDate) }}</small>

    <div class="form-error">
        {{ form_errors(form.dueDate) }}
    </div>
</div>
```

Если мы выводим все поля вручную и при этом используем защиту от CSRF, важно не забыть вывести поле _token - либо вручную, либо рекомендуемым способом: вызовом {{ form_rest(form) }}, который выведет всё, что мы не вывели вручную (удобно для вывода hidden-полей).

Можно "вручную" обратиться к значениям объектов полей (таким как id, name и label) через свойство vars:

```TWIG
{{ form.task.vars.id }}
```

## Темы форм
Функции - это удобно, когда нужно поменять вид одного или нескольких полей, но так мы не сможем настроить вид для всех остальных форм приложения. Если мы хотим, например, применить CSS-фреймворк, используемый в остальном приложении, гораздо лучше использовать т.н. темы.

### Встроенные темы Symfony 
Есть ряд тем, которые уже встроены в Symfony и предназначены для лёгкой интеграции с популярными CSS-фреймворками. 

* form_div_layout.html.twig - каждое поле заворачивается в `<div>` (этот шаблон используется по умолчанию)
* form_table_layout.html.twig - заворачивает всю форму в `<table>`, каждое поле - в отдельный `<tr>`
* bootstrap_3_layout.html.twig - заворачивает все поля в `<div>` применяя подходящие CSS-классы фреймворка Bootstrap 3
* bootstrap_3_horizontal_layout.html.twig - похожа на предыдущую тему, но используется горизонтальное размещение (подпись и виджет в одной строке)

То же самое для Bootstrap 4 и Bootstrap 5:

bootstrap_4_layout.html.twig

bootstrap_4_horizontal_layout.html.twig

bootstrap_5_layout.html.twig 

bootstrap_5_horizontal_layout.html.twig

Аналогично для фреймворков Foundation 5, Foundation 6 

foundation_5_layout.html.twig

foundation_6_layout.html.twig


tailwind_2_layout.html.twig - заворачивает каждое поле формы в `<div>` с абсолютным минимумов стилей, на основе плагина для форм Tailwind CSS.

### Применение тем ко всем формам

По умолчанию, Symfony будет использовать тему form_div_layout.html.twig. Если нужно использовать другую тему для всех форм приложения, нужно настроить опцию twig.form_themes

```YAML
# config/packages/twig.yaml
twig:
    form_themes: ['bootstrap_5_horizontal_layout.html.twig']
    # ...
```
Можно указать несколько тем, тогда если какая-то тема не переопределяет всех элементов - Symfony использует следующую.

### Применение темы к отдельной форме

Если зачем-то нужно применить тему к одной отдельной форме, можно воспользоваться управляющей конструкцией Twig form_theme:

```TWIG
{% form_theme form 'foundation_5_layout.html.twig' %}

{{ form_start(form) }}
    {# ... #}
{{ form_end(form) }}
```
Первый аргумент (в примере - form) - это имя переменной, в которой хранится view, второй аргумент - название twig-шаблона, задающего тему формы.

Можно применить и несколько тем:
```TWIG
{% form_theme form with [
    'foundation_5_layout.html.twig',
    'form/my_custom_theme.html.twig'
] %}
```

Можно так же применить тему не ко всей форме, а к какой-то подформе

```TWIG
{% form_theme form 'form/my_custom_theme.html.twig' %}
{% form_theme form.a_child_form 'form/my_other_theme.html.twig' %}
```

Глобально выбранные в конфиге темы будут применены к каждой форме, даже если для неё форма была выбрана отдельно тегом form_theme. 
Чтобы отключить лишние тему, нужно использовать модификатор only:

```TWIG
{% form_theme form with ['foundation_5_layout.html.twig'] only %}
```

### Создание собственных тем форм
Symfony использует Twig-блоки для рендера каждой части формы, подписей полей, ошибок, тегов `<input>`, `<select>` и т.д. Тема - это Twig шаблон с одним или более блоками - теми, которые мы хотим использовать при рендере формы. Предположим, полфе формы, которое соответствует числовому значению age. Если добавим это в шаблон:
```TWIG
{{ form_widget(form.age) }}
```
сгенерируется HTML содержимое примерно такого вида (зависит от глобально настроенных для приложения тем)
```HTML
<input type="number" id="form_age" name="form[age]" required="required" value="33"/>
```

Symfony использует Twig-блок, называемый integer_widget для рендера этого поля. Это потому, что тип поля - integer  и мы рендерим его widget (то есть поле ввода, без подписи, ошибок и справки). Соответственно, если мы хотим создать свою тему - понять, какой блок переопределить. 
* Если мы хотим переопределить все поля одного типа (например, `<textarea>`), блок должен называться (название типа)_(название части), например, textarea_widget
* Если мы хотим настроить только одно поле по его id, блок должен называться `_(id)_(название части)`, например, _product_description_widget. id состоит из названия форма и названия поля. Название формы задаётся вручную или генерируется автоматически исходя из названия класса (например, ProductType станет product). Проще всего точно узнать id - посмотреть html-код сгенерированной страницы.
В обоих случаях название части - это label, errors, help, widget или row, как и выше.

* Если мы хотим переопределить поле по типу, то блок должен называться (тип)_(название части), например, textarea_errors 
