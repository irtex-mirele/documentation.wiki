![](https://i.ibb.co/9Y8Fg0H/Router-Security.png)

To avoid having to check the validity of the request manually, you can use a ready-made solution - strategies. Their use is quite simple

```php
<?php

namespace Mirele\Network;

use Mirele\Compound\Response;
use Mirele\Framework\Request;
use Mirele\Framework\Strategy;
use Mirele\Framework\Strategists\CompoundPrivate;

/**
 * Class Request_PATH
 * @package Mirele\Network
 * @alias PATH
 * @description Endpoint serves to ...
 * @version 1.0.0
 */
class Request_PATH extends Request
{

    /**
     * The __invoke method is used to compile (if necessary) and process a request with the transferred parameters.
     * The query object also supports working with the 'handler' method, but its use is not recommended.
     *
     * PHPDOC: The __invoke method is called when a script tries to call an object as a function.
     *
     * @param $request array $_REQUEST
     * @return object|array|Response|boolean|string
     * @link https://php.net/manual/en/language.oop5.magic.php#language.oop5.magic.invoke
     */
    public function __invoke(array $request)
    {

        /**
         * Create and transmit as a parameter 'strategy' the strategy object.
         * If successful, execute the function passed with the 'next' method,
         * if unsuccessful, execute the function passed with the 'reject' method
         *
         * @param Strategy $strategy Created strategy object
         */
        return $this->useAuthorizationStrategy(new CompoundPrivate)->next(function ($a) {

            return new Response([], 200);

        }
        )->reject(function ($a) {

            return new Response(Response::PATTERN_403, 403);

        }
        )();
    }

}
```
<sub><sup><b>Explanation of the code:</b> Route code with strategy</sup></sub>
