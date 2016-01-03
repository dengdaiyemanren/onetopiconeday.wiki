````java
package com.xxx.openas.javascript;

import com.xxx.bme.commons.om.log.DebugLog;
import com.xxx.bme.commons.om.log.LogFactory;
import com.xxx.openas.javascript.exception.JSEngineException;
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
````java
package com.xxx.openas.javascript;

import com.xxx.bme.commons.om.log.DebugLog;
import com.xxx.bme.commons.om.log.LogFactory;
import com.xxx.openas.javascript.exception.JSEngineException;
import java.io.Reader;
import java.util.HashMap;
import java.util.Map;
import java.util.Set;
import javax.script.Compilable;
import javax.script.CompiledScript;
import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;
import javax.script.ScriptException;

public class JSManagerImpl
  implements JSManager
{
  private static final DebugLog logger = LogFactory.getDebugLog(JSManagerImpl.class);

  private Map<String, JSProvider> providerMap = new HashMap();

  private Map<String, CompiledScript> compliedMap = new HashMap();
  private ScriptEngine engine;

  public ScriptEngine getEngine()
  {
    return this.engine;
  }

  public void setEngine(ScriptEngine engine)
  {
    this.engine = engine;
  }

  public void init()
  {
    ScriptEngineManager manager = new ScriptEngineManager();

    this.engine = manager.getEngineByName("JavaScript");

    logger.info("JS manager init successful");
  }

  public CompiledScript getCompiledScript(String key)
    throws JSEngineException
  {
    CompiledScript script = null;

    if (this.compliedMap.containsKey(key))
    {
      logger.info("Script with id : " + key + " existed in cache,and will return from cache");
      script = (CompiledScript)this.compliedMap.get(key);
      return script;
    }

    logger.info("Script with id : " + key + " not existed in cache,and will load by providers");
    Object jsFile = getJSFromProviermap(key);

    if (jsFile != null)
    {
      logger.info("Script with id : " + key + " got from providers");
      try
      {
        script = complieScript(jsFile);
      }
      catch (Exception e)
      {
        logger.info("Complie script failure,id:" + key, e);

        throw new JSEngineException("Complie script failure,id:" + key, e);
      }

      logger.info("Script with id : " + key + " complie successful and will put to cache");
      this.compliedMap.put(key, script);

      return script;
    }

    logger.error("No file in cache or depository");
    throw new JSEngineException("No file in cache or depository ");
  }

  public Map<String, Object> getProviderScripts(String providerKey)
  {
    JSProvider jsProvider = (JSProvider)this.providerMap.get(providerKey);

    Map scriptsMap = jsProvider.loadAll();

    return scriptsMap;
  }

  public Object get(String jsID)
  {
    Object jsFile = getJSFromProviermap(jsID);

    if (jsFile != null) {
      return jsFile;
    }
    logger.error("JS file, ID:" + jsID + " not found");

    throw new JSEngineException("JS file, ID:" + jsID + " not found");
  }

  public void put(String key, String Object)
  {
    CompiledScript complieScript = complieScript(Object);

    if (this.compliedMap.containsKey(key)) {
      logger.info("Script with ID : " + key + " has exist in cache, and will overload to cache");
    }

    logger.info("Now to put script with ID : " + key + " into cache");

    this.compliedMap.put(key, complieScript);
  }

  public boolean refresh(String key)
    throws JSEngineException
  {
    logger.info("Refresh script with ID : " + key);

    Object jsFile = getJSFromProviermap(key);

    if (jsFile != null)
    {
      if (!this.compliedMap.containsKey(key))
      {
        logger.info("Script with ID : " + key + " is not in cache,and refresh action will put it to cache");
      }

      CompiledScript complieScript = complieScript(jsFile);

      logger.info("Script with ID : " + key + " refresh to cache");
      this.compliedMap.put(key, complieScript);

      return true;
    }

    logger.info("No file in depository, can not refresh");
    throw new JSEngineException("No file in depository, can not refresh");
  }

  public JSProvider getJsProvider(String key)
  {
    if (this.providerMap.containsKey(key))
    {
      return (JSProvider)this.providerMap.get(key);
    }

    logger.error("No provider with id:" + key + " exist in providerMap");

    throw new JSEngineException("No provider with id:" + key + " exist in providerMap");
  }

  public void setJsProvider(Map<String, JSProvider> jsProviderMap)
  {
    if (!jsProviderMap.isEmpty())
    {
      this.providerMap.putAll(jsProviderMap);
    }
  }

  private CompiledScript complieScript(Object js)
  {
    Compilable comEngine = (Compilable)this.engine;

    if ((js instanceof Reader))
    {
      Reader jsReaderPattern = (Reader)js;
      try
      {
        return comEngine.compile(jsReaderPattern);
      }
      catch (ScriptException e)
      {
        logger.error("Complie script with type reader failure", e);
        throw new JSEngineException("Complie script with type reader failure", e);
      }
    }

    if ((js instanceof String))
    {
      String jsStringPattern = (String)js;
      try
      {
        return comEngine.compile(jsStringPattern);
      }
      catch (ScriptException e)
      {
        logger.error("Complie script with type string failure", e);
        throw new JSEngineException("Complie script with type string failure", e);
      }

    }

    logger.error("Engin do not support this type JS content, support type: String or Reader");
    throw new JSEngineException("Engin do not support this type JS content, support type: String or Reader");
  }

  private void loadAllProvider()
  {
    Set providerKeySet = this.providerMap.keySet();

    for (String providerKey : providerKeySet)
    {
      loadSpecifyProvider((JSProvider)this.providerMap.get(providerKey));
    }
  }

  private void loadSpecifyProvider(JSProvider provider)
  {
    Map jsMap = provider.loadAll();

    Set keySet = jsMap.keySet();
    try
    {
      for (String key : keySet)
      {
        Object js = jsMap.get(key);

        CompiledScript comScript = complieScript(js);

        this.compliedMap.put(key, comScript);
      }
    }
    catch (Exception e)
    {
      logger.error("Error when jsmanager complie javascript:", e);
      throw new JSEngineException("Error when jsmanager complie javascript:", e);
    }
  }

  private Object getJSFromProviermap(String key)
  {
    Object jsFile = null;

    Set providerKeySet = this.providerMap.keySet();

    for (String providerKey : providerKeySet)
    {
      jsFile = ((JSProvider)this.providerMap.get(providerKey)).load(key);

      if (jsFile != null) {
        break;
      }
    }
    return jsFile;
  }
}
````
````java
package com.xxx.openas.javascript;

import com.xxx.bme.commons.om.log.DebugLog;
import com.xxx.bme.commons.om.log.LogFactory;
import com.xxx.openas.javascript.exception.JSEngineException;
import javax.script.CompiledScript;
import javax.script.Invocable;
import javax.script.ScriptEngine;
import javax.script.ScriptException;

public class JSEngineImpl
  implements JSEngine
{
  private static final DebugLog logger = LogFactory.getDebugLog(JSEngineImpl.class);
  private JSManager jsManager;

  public JSManager getJsManager()
  {
    return this.jsManager;
  }

  public void setJsManager(JSManager jsManager)
  {
    this.jsManager = jsManager;
  }

  public Object excuteFunction(String key, String name, Object[] params)
    throws JSEngineException
  {
    logger.info("Excute Java Script function : " + name + " ,Java Script ID : " + key);

    CompiledScript comScript = this.jsManager.getCompiledScript(key);

    Object result = null;
    try
    {
      comScript.eval();
    }
    catch (ScriptException e)
    {
      logger.error("Java Script : " + name + " eval fail , id:" + key, e);
      throw new JSEngineException("Java Script : " + name + " eval fail , id:" + key, e);
    }

    Invocable invoEngine = getInvoEngine(comScript);
    try
    {
      result = invoEngine.invokeFunction(name, params);
    }
    catch (ScriptException e)
    {
      logger.error("Invoke function:" + name + " fail, Java Script ID : " + key, e);
      throw new JSEngineException("Invoke function:" + name + " fail, Java Script ID : " + key, e);
    }
    catch (NoSuchMethodException e)
    {
      logger.error("Invoke function:" + name + " fail, Java Script ID : " + key, e);
      throw new JSEngineException("Invoke function:" + name + " fail, Java Script ID : " + key, e);
    } catch (Throwable t) {
      logger.error("Invoke function:" + name + " fail, Java Script ID : " + key, t);
    }

    return result;
  }

  public Object excuteStoreScript(String key)
    throws JSEngineException
  {
    logger.info("Excute Java Script  and Java Script ID : " + key);

    CompiledScript comScript = this.jsManager.getCompiledScript(key);

    Object result = null;
    try
    {
      result = comScript.eval();
    }
    catch (ScriptException e)
    {
      logger.error("Excute store script fail, ID : " + key, e);
      throw new JSEngineException("Excute store script fail:", e);
    }

    return result;
  }

  public Object excuteScript(String script)
    throws JSEngineException
  {
    logger.info("Excute specify Java Script");

    Object result = null;

    JSManagerImpl jsManagerImpl = (JSManagerImpl)this.jsManager;

    ScriptEngine engin = jsManagerImpl.getEngine();
    try
    {
      result = engin.eval(script);
    }
    catch (ScriptException e)
    {
      logger.error("Excute point script fail", e);
      throw new JSEngineException("Excute point script fail:", e);
    }

    return result;
  }

  private Invocable getInvoEngine(CompiledScript script)
  {
    ScriptEngine engine = script.getEngine();

    Invocable invoEngine = (Invocable)engine;

    return invoEngine;
  }
}
````