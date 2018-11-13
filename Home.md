Example usage:

        $view = $this->objectManager->get(\Saccas\Mjml\View\MjmlBasedView::class);
        $view->setFormat('html');
        $view->setControllerContext($controllercontext);
        $view->setTemplate($templatename);
        $view->setPartialRootPaths([
            0 => 'EXT:yourExtension/Resources/Private/Partials/',
            100 => 'EXT:yourOtherExtension/Resources/Private/Partials/'
        ]);

        $view->assign('value', $value);
        $view->render();
