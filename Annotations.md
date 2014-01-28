Currently while developing Consulo u can access to all [Lombok](http://projectlombok.org/) annotations. And some others:

* `@org.consulo.lombok.annotations.Bundle`

  *from*

                @Bundle({BUNDLE_NAME})
                public class {NAME}
                {
                }

  *to*

                public class {NAME} extends AbstractBundle
                {
                        private static final {NAME} ourInstance = new {NAME}();

                        private {NAME}()
                        {
                                super({BUNDLE_NAME});
                        }

                        public static String message(@PropertyKey(resourceBundle = {BUNDLE_NAME}) String key, Object... params)
                        {
                                return ourInstance.getMessage(key, params);
                        }

                        public static String message(@PropertyKey(resourceBundle = {BUNDLE_NAME}) String key, Object... params)
                        {
                                return ourInstance.getMessage(key, params);
                        }
                }


* `@org.consulo.lombok.annotations.Logger`

  *from*

                @Logger
                public class {NAME}
                {
                }

  *to*

                public class {NAME}
                {
                        private static final Logger LOGGER = Logger.getInstance({NAME}.class);
                }


* `@org.consulo.lombok.annotations.ApplicationService`

  *from*

                @ApplicationService
                public class {NAME}
                {
                }

  *to*

                public class {NAME}
                {
                        public static {NAME} getInstance()
                        {
                                return ServiceManager.getService({NAME}.class);
                        }
                }


* `@org.consulo.lombok.annotations.ProjectService`

  *from*

                @ProjectService
                public class {NAME}
                {
                }

  *to*

                public class {NAME}
                {
                        public static {NAME} getInstance(Project project)
                        {
                                return ServiceManager.getService(project, {NAME}.class);
                        }
                }


* `@org.consulo.lombok.annotations.ModuleService`

  *from*

                @ModuleService
                public class {NAME}
                {
                }

  *to*

                public class {NAME}
                {
                        public static {NAME} getInstance(Module module)
                        {
                                return ModuleServiceManager.getService(module, {NAME}.class);
                        }
                }


* `@org.consulo.lombok.annotations.ArrayFactoryFields`

  *from*

                @ArrayFactoryFields
                public class {NAME}
                {
                }

  *to*

                public class {NAME}
                {
                        public static final {NAME} EMPTY_ARRAY = new {NAME}[0];

                        public static final ArrayFactory<{NAME}> ARRAY_FACTORY = new ArrayFactory<{NAME}>()
                        {
                                public {NAME}[] create(int count)
                                {
                                        return count == 0 ? EMPTY_ARRAY : new {NAME}[count];
                                }
                        };
                }