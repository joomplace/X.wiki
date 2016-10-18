```PHP
namespace Joomplace\Example\Admin\Controller;

use Joomplace\Library\JooYii\Controller as Controller;

defined('_JEXEC') or die;

class Examples extends Controller
{

  public function index($limit = false, $limitstart = 0, $view = false){
    $model = $this->getModel();
    $items = $model->getList($limitstart,$limit);
    $pagination = $model->getPagination();
    $vars = array(
        'items' => $items,
        'pagination' => $pagination,
    );
    echo $this->render('examples',$vars);
  }

}
```