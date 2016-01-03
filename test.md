````java
package com.huawei.openas.javascript;

import com.huawei.bme.commons.om.log.DebugLog;
import com.huawei.bme.commons.om.log.LogFactory;
import com.huawei.openas.javascript.exception.JSEngineException;
import java.util.HashMap;
import java.util.Map;

public class JSEngineFactory
{
  private static final DebugLog logger = LogFactory.getDebugLog(JSEngineFactory.class);

  private JSEngineImpl jsEngine = null;

  private JSManagerImpl jsManger = null;

  private Map<String, JSProvider> providerMap = new HashMap();

  private JSProvider jsProvider = new DefaultProvider();

  public void setJsManger(JSManagerImpl jsManger)
  {
    this.jsManger = jsManger;
  }

  public JSProvider getJsProvider()
  {
    return this.jsProvider;
  }

  public void setJsProvider(JSProvider jsProvider)
  {
    this.jsProvider = jsProvider;
  }

  public Map<String, JSProvider> getProviderMap()
  {
    return this.providerMap;
  }

  public void setProviderMap(Map<String, JSProvider> providerMap)
  {
    this.providerMap = providerMap;
  }

  public void init()
  {
    logger.info("JSEngine now to init");

    this.jsEngine = new JSEngineImpl();

    this.jsManger = new JSManagerImpl();

    this.jsEngine.setJsManager(this.jsManger);

    this.jsManger.setJsProvider(this.providerMap);

    this.jsManger.init();
  }

  public JSManagerImpl getJsManger()
  {
    if (this.jsManger != null) {
      return this.jsManger;
    }
    logger.error("jsManger has not init,please init before get");

    throw new JSEngineException("jsManger has not init,plz init before get");
  }

  public JSEngine getEngine()
  {
    if (this.jsEngine != null) {
      return this.jsEngine;
    }
    logger.error("jsengine has not init,please init before get");

    throw new JSEngineException("jsengine has not init,plz init before get");
  }
}
````