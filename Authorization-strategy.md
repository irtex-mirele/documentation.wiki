```php
<?php

namespace Mirele\Framework\Strategists;

use Mirele\Framework\Strategy;

class CompoundPrivate extends Strategy {

    /**
     * @handler
     */
    protected function handler (array $data)
    {
        if (is_user_logged_in() and current_user_can(MIRELE_RIGHTS['page']['edit'])) {

            // The user fits the criteria of the strategy. Giving access 
            return true;

        } else {

            // User cannot be authorized
            return false;

        }
    }

}
```