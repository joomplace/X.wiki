```PHP
namespace Joomplace\Example\Admin;

defined('_JEXEC') or die;

class Component extends \Joomplace\Library\JooYii\Component{

    protected $_default_controller = 'dashboard';
    protected $_default_task = 'index';

	protected function setNamespace()
	{
		$this->_namespace = __NAMESPACE__;
	}

	protected function preExecution(){
	// pre execution things if needed
	}

}
```