```PHP
namespace Joomplace\Example\Admin;

defined('_JEXEC') or die;
define('DS',DIRECTORY_SEPARATOR);

jimport('jooyii.autoloader',JPATH_LIBRARIES.DS);

$component = new Component();
$component->execute();
```