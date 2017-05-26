# 生命周期分析
## onCreate
```
@Override
public void onCreate(Bundle icicle) {
    super.onCreate(icicle);
    //添加xml文件，虽然里面什么都没有有个dummy，但是会被清除掉
    addPreferencesFromResource(R.xml.wifi_settings);
    //初始化添加网络项，6.0是放在OptionMenu里面
    mAddPreference = new Preference(getContext());
    mAddPreference.setIcon(R.drawable.ic_menu_add_inset);
    mAddPreference.setTitle(R.string.wifi_add_network);

    //初始化Wifi强度Icon的缓存
    mUserBadgeCache = new AccessPointPreference.UserBadgeCache(getPackageManager());
    
    //开启一个工作线程给WifiTracker用
    mBgThread = new HandlerThread(TAG, Process.THREAD_PRIORITY_BACKGROUND);
    mBgThread.start();
}
```
## onActivityCreated
```
@Override
public void onActivityCreated(Bundle savedInstanceState) {
    super.onActivityCreated(savedInstanceState);

    //初始化WifiTracker，用于扫描Wifi热点的，比较重要的一个类
    mWifiTracker =
            new WifiTracker(getActivity(), this, mBgThread.getLooper(), true, true, false);
    //获取WifiManager
    mWifiManager = mWifiTracker.getManager();
    //监听连接、保存、取消保存的事件，注意：这里只是监听Wifi是否存在，真正的验证Wifi密码等不是在这个地方进行监听的
    mConnectListener = new WifiManager.ActionListener() {
                                @Override
                                public void onSuccess() {
                                }
                                @Override
                                public void onFailure(int reason) {
                                    Activity activity = getActivity();
                                    if (activity != null) {
                                        Toast.makeText(activity,
                                            R.string.wifi_failed_connect_message,
                                            Toast.LENGTH_SHORT).show();
                                    }
                                }
                            };

    mSaveListener = new WifiManager.ActionListener() {
                            @Override
                            public void onSuccess() {
                            }
                            @Override
                            public void onFailure(int reason) {
                                Activity activity = getActivity();
                                if (activity != null) {
                                    Toast.makeText(activity,
                                        R.string.wifi_failed_save_message,
                                        Toast.LENGTH_SHORT).show();
                                }
                            }
                        };

    mForgetListener = new WifiManager.ActionListener() {
                                @Override
                                public void onSuccess() {
                                }
                                @Override
                                public void onFailure(int reason) {
                                    Activity activity = getActivity();
                                    if (activity != null) {
                                        Toast.makeText(activity,
                                            R.string.wifi_failed_forget_message,
                                            Toast.LENGTH_SHORT).show();
                                    }
                                }
                            };
    //获取非正常退出的状态，包括跳转、HOME、转屏等
    if (savedInstanceState != null) {
        mDialogMode = savedInstanceState.getInt(SAVE_DIALOG_MODE);
        if (savedInstanceState.containsKey(SAVE_DIALOG_ACCESS_POINT_STATE)) {
            mAccessPointSavedState =
                savedInstanceState.getBundle(SAVE_DIALOG_ACCESS_POINT_STATE);
        }

        if (savedInstanceState.containsKey(SAVED_WIFI_NFC_DIALOG_STATE)) {
            mWifiNfcDialogSavedState =
                savedInstanceState.getBundle(SAVED_WIFI_NFC_DIALOG_STATE);
        }
    }
    //这段代码没用到过，不知道是什么意思,START
    // if we're supposed to enable/disable the Next button based on our current connection
    // state, start it off in the right state
    Intent intent = getActivity().getIntent();
    mEnableNextOnConnection = intent.getBooleanExtra(EXTRA_ENABLE_NEXT_ON_CONNECT, false);

    if (mEnableNextOnConnection) {
        if (hasNextButton()) {
            final ConnectivityManager connectivity = (ConnectivityManager)
                    getActivity().getSystemService(Context.CONNECTIVITY_SERVICE);
            if (connectivity != null) {
                NetworkInfo info = connectivity.getNetworkInfo(
                        ConnectivityManager.TYPE_WIFI);
                changeNextButtonState(info.isConnected());
            }
        }
    }
    //这段代码没用到过，不知道是什么意思,END
    //监听长按事件
    registerForContextMenu(getListView());
    //设置显示OptionMenu
    setHasOptionsMenu(true);

    if (intent.hasExtra(EXTRA_START_CONNECT_SSID)) {
        mOpenSsid = intent.getStringExtra(EXTRA_START_CONNECT_SSID);
        onAccessPointsChanged();
    }
}
```

## onStart

```
@Override
public void onStart() {
    super.onStart();
    //初始化Wifi的开关
    // On/off switch is hidden for Setup Wizard (returns null)
    mWifiEnabler = createWifiEnabler();
}
```

## onResume

```
 @Override
public void onResume() {
    final Activity activity = getActivity();
    super.onResume();
    //移除dummy preference，这个preference没什么用
    removePreference("dummy");
    //监听Wifi的状态并根据Wifi的状态打开和关闭Wifi的开关
    if (mWifiEnabler != null) {
        mWifiEnabler.resume(activity);
    }
    //开始跟踪Wifi，里面注册了一个广播，会自动连接Wifi
    mWifiTracker.startTracking();
    activity.invalidateOptionsMenu();
}
```

## 总结
WifiSettings的生命周期方法只是一个做初始化的地方，最主要的方法和内容都在WifiTracker和AccessPoint里面
重要的两个方法
1. onActivityCreated里面
```
//初始化WifiTracker，扫描Wifi热点并管理它
//params1: Context context
//params2: WifiListener wifiListener, 用于回调WifiTracker扫描结果的，Wifi最主要的类
//params3: Looper workerLooper, 工作线程的Looper
//params4: boolean includeSaved, 扫描的时候是否包括已保存的网络
//params5: boolean includeScans, 包括普通的网络，这个一般都要为true，不然会报错
//params6: boolean includePasspoints, 包括没有密码的网络
mWifiTracker =new WifiTracker(getActivity(), this, mBgThread.getLooper(), true, true, false);
```
2. onResume
```
//这个才是连接Wifi后检查密码错误的注册监听，里面是一个广播，如果密码错误通过这个广播回调
mWifiTracker.startTracking();
```

# 重要回调方法
## WifiTracker.WifiListener
```
//重要的是onAccessPointsChanged和onWifiStateChanged方法，这两个方法的回调会更新UI
public interface WifiListener {
    /**
        * Called when the state of Wifi has changed, the state will be one of
        * the following.
        *
        * <li>{@link WifiManager#WIFI_STATE_DISABLED}</li>
        * <li>{@link WifiManager#WIFI_STATE_ENABLED}</li>
        * <li>{@link WifiManager#WIFI_STATE_DISABLING}</li>
        * <li>{@link WifiManager#WIFI_STATE_ENABLING}</li>
        * <li>{@link WifiManager#WIFI_STATE_UNKNOWN}</li>
        * <p>
        *
        * @param state The new state of wifi.
        */
    void onWifiStateChanged(int state);

    /**
        * Called when the connection state of wifi has changed and isConnected
        * should be called to get the updated state.
        */
    void onConnectedChanged();

    /**
        * Called to indicate the list of AccessPoints has been updated and
        * getAccessPoints should be called to get the latest information.
        */
    void onAccessPointsChanged();
}
```
```
@Override
public void onWifiStateChanged(int state) {
    switch (state) {
        case WifiManager.WIFI_STATE_ENABLING:
            //当Wifi最上面的开关开的时候，正在打开Wifi的时候
            addMessagePreference(R.string.wifi_starting);
            setProgressBarVisible(true);
            break;

        case WifiManager.WIFI_STATE_DISABLED:
            //Wifi已经关闭的时候
            setOffMessage();
            setProgressBarVisible(false);
            break;
    }
}
```

```
//真正更新Preference的地方
@Override
public void onAccessPointsChanged() {
    // Safeguard from some delayed event handling
    if (getActivity() == null) return;
    //访客模式下不能连接Wifi
    if (isUiRestricted()) {
        if (!isUiRestrictedByOnlyAdmin()) {
            addMessagePreference(R.string.wifi_empty_list_user_restricted);
        }
        getPreferenceScreen().removeAll();
        return;
    }
    //获取Wifi当前的状态
    final int wifiState = mWifiManager.getWifiState();

    switch (wifiState) {
        case WifiManager.WIFI_STATE_ENABLED:
            // AccessPoints are automatically sorted with TreeSet.
            //获取AccessPoints(可连接的热点), AccessPoint包含了Wifi热点的所有信息，WifiTracker获取到的Wifi信息都是传递给它的
            final Collection<AccessPoint> accessPoints =
                    mWifiTracker.getAccessPoints();
            
            boolean hasAvailableAccessPoints = false;
            int index = 0;
            //移除所有的Preference，多了一个加入缓存的动作
            cacheRemoveAllPrefs(getPreferenceScreen());
            for (AccessPoint accessPoint : accessPoints) {
                // Ignore access points that are out of range.
                //忽略信号太弱的Wifi热点
                if (accessPoint.getLevel() != -1) {
                    String key = accessPoint.getBssid();
                    if (TextUtils.isEmpty(key)) {
                        key = accessPoint.getSsidStr();
                    }
                    hasAvailableAccessPoints = true;
                    LongPressAccessPointPreference pref = (LongPressAccessPointPreference)
                            getCachedPreference(key);
                    if (pref != null) {
                        pref.setOrder(index++);
                        continue;
                    }
                    //创建AccessPointPreference, 显示Wifi的热点
                    LongPressAccessPointPreference
                            preference = new LongPressAccessPointPreference(accessPoint,
                            getPrefContext(), mUserBadgeCache, false,
                            R.drawable.ic_wifi_signal_0, this);
                    preference.setKey(key);
                    //进行排序，index越小，排的越前面
                    preference.setOrder(index++);
                    if (mOpenSsid != null && mOpenSsid.equals(accessPoint.getSsidStr())
                            && !accessPoint.isSaved()
                            && accessPoint.getSecurity() != AccessPoint.SECURITY_NONE) {
                        onPreferenceTreeClick(preference);
                        mOpenSsid = null;
                    }
                    getPreferenceScreen().addPreference(preference);
                    accessPoint.setListener(this);
                    preference.refresh();
                }
            }
            removeCachedPrefs(getPreferenceScreen());
            if (!hasAvailableAccessPoints) {
                setProgressBarVisible(true);
                Preference pref = new Preference(getContext()) {
                    @Override
                    public void onBindViewHolder(PreferenceViewHolder holder) {
                        super.onBindViewHolder(holder);
                        // Show a line on each side of add network.
                        holder.setDividerAllowedBelow(true);
                    }
                };
                pref.setSelectable(false);
                pref.setSummary(R.string.wifi_empty_list_wifi_on);
                pref.setOrder(0);
                pref.setKey(PREF_KEY_EMPTY_WIFI_LIST);
                getPreferenceScreen().addPreference(pref);
                mAddPreference.setOrder(1);
                getPreferenceScreen().addPreference(mAddPreference);
            } else {
                mAddPreference.setOrder(index++);
                getPreferenceScreen().addPreference(mAddPreference);
                setProgressBarVisible(false);
            }
            if (mScanMenuItem != null) {
                mScanMenuItem.setEnabled(true);
            }
            break;

        case WifiManager.WIFI_STATE_ENABLING:
            getPreferenceScreen().removeAll();
            setProgressBarVisible(true);
            break;

        case WifiManager.WIFI_STATE_DISABLING:
            addMessagePreference(R.string.wifi_stopping);
            setProgressBarVisible(true);
            break;

        case WifiManager.WIFI_STATE_DISABLED:
            setOffMessage();
            setProgressBarVisible(false);
            if (mScanMenuItem != null) {
                mScanMenuItem.setEnabled(false);
            }
            break;
    }
}
```

