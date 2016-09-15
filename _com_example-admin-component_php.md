```PHP
namespace Joomplace\Example\Admin;

defined('_JEXEC') or die;

class Component extends \Joomplace\Library\JooYii\Component{

	/**
	 * Execute the controller.
	 *
	 * @return  boolean  True if controller finished execution, false if the controller did not
	 *                   finish execution. A controller might return false if some precondition for
	 *                   the controller to run has not been satisfied.
	 *
	 * @since   12.1
	 * @throws  LogicException
	 * @throws  RuntimeException
	 */
	public function execute(){

		$app = $this->getApplication();
    	$gconfig = \JFactory::getConfig();
		$input = $this->getInput();
    	$cconfig = \JComponentHelper::getParams($input->get('option'));
		$namespace = 'Joomplace\\Example\\Admin';

		$controller = $input->getString('controller','list');
    	$task = explode('.',$input->getString('task','index'));
    	$action = $task[0];
		$input->set('view',$input->getString('view','list'));

		$controllerClass     = $this->getController($namespace.'\\Controller\\'.$controller);

    	\Joomplace\Library\JooYii\Helper::callBindedFunction($controllerClass,$action,array($input,$cconfig,$gconfig));

		return true;
	}

}
```