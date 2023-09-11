Модуль для сетевых вызовов (замена curl или поточным операциям с сетью в PHP)

# Требования и установка

* PHP 7.2.5+
* allow_url_fopen в php.ini для использования встроенного управления потоками PHP
* Настроенный curl для использования curl (без curl можно обойтись если не нужны параллельные запросы)
* Composer


    composer require guzzlehttp/guzzle:^7.0

Если композер для проекта ещё не настроен, добавить в index.php:

    require 'vendor/autoload.php';

# Создание объекта
    use GuzzleHttp\Client;

    $client = new Client([
        'base_uri' => 'http://httpbin.org',
        'timeout'  => 2.0,
    ]);


# Правила вычисления URL при запросе
Базовый адрес при создании клиента+относительный путь указанный в методах запроса по RFC 3986
![таблица](https://docs.google.com/drawings/d/e/2PACX-1vRFDf0lOxSJ22MxMivteDrWNP1Fobbopw2vcards92XbuzvDDAymgwvPjIKAREJJPXigLd6pmgF1e7j/pub?w=873&h=322)

# Выполнение запросов к REST

    $response = $client->get('http://httpbin.org/get');
    $response = $client->delete('http://httpbin.org/delete');
    $response = $client->head('http://httpbin.org/get');
    $response = $client->options('http://httpbin.org/get');
    $response = $client->patch('http://httpbin.org/patch');
    $response = $client->post('http://httpbin.org/post');
    $response = $client->put('http://httpbin.org/put');


# Подготовка запроса с отложенной отправкой

    use GuzzleHttp\Psr7\Request;

    $request = new Request('PUT', 'http://httpbin.org/put');
    $response = $client->send($request, ['timeout' => 2]);


# Обработка ответа

$response в примерах выше - это Psr\Http\Message\ResponseInterface из PSR-7 со всеми вытекающими:

    $code = $response->getStatusCode(); // 200
    $reason = $response->getReasonPhrase(); // OK
    if ($response->hasHeader('Content-Length')) {
        echo "It exists";
    }
    echo $response->getHeader('Content-Length')[0];
    foreach ($response->getHeaders() as $name => $values) {
        echo $name . ': ' . implode(', ', $values) . "\r\n";
    }


# Получение данных ответа
    $body = $response->getBody(); //Получаем Stream
    echo $body; // неявное приведение к строке всего ответа
    $stringBody = (string) $body; // явное приведение к строке всего ответа
    $tenBytes = $body->read(10); // работа с потоком
    $remainingBytes = $body->getContents();


# Формирование строки запроса
    $response = $client->request('GET', 'http://httpbin.org?foo=bar'); 

неудобно для сложных запросов, можно использовать http_build_query, а можно доверить это guzzle
    
    $client->request('GET', 'http://httpbin.org', [
        'query' => ['foo' => 'bar']
    ]);

# Загрузка данных

Передача тела в виде строки:

    $r = $client->request('POST', 'http://httpbin.org/post', [
        'body' => 'raw data'
    ]);

Передача содержимого файла:

    $body = Psr7\Utils::tryFopen('/path/to/file', 'r');
    $r = $client->request('POST', 'http://httpbin.org/post', ['body' => $body]);

Передача JSON:

    $r = $client->request('PUT', 'http://httpbin.org/put', [
        'json' => ['foo' => 'bar']
    ]);

# Отправка данных формы

Отправка данных как application/x-www-form-urlencoded:

    $response = $client->request('POST', 'http://httpbin.org/post', [
        'form_params' => [
            'field_name' => 'abc',
            'other_field' => '123',
            'nested_field' => [
                'nested' => 'hello'
            ]
        ]
    ]);

