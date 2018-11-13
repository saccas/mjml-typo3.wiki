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

Know problems:

> "Could not analyse class: "Saccas\Mjml\Domain\Renderer\Renderer" maybe not loaded or no autoloader? Class Saccas\Mjml\Domain\Renderer\Renderer does not exist"

Try to clean the caches in the Install tool with "Clear all caches including PHP opcode cache"