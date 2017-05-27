# WifiSettings生命周期分析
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

# WifiSettings重要回调方法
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
            //移除缓存的Preference
            removeCachedPrefs(getPreferenceScreen());
            if (!hasAvailableAccessPoints) {
                //没有可用的Wifi热点则添加一个提示的Prefernce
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
                //添加“添加网络”的Preference
                mAddPreference.setOrder(1);
                getPreferenceScreen().addPreference(mAddPreference);
            } else {
                //添加网络的Preference
                mAddPreference.setOrder(index++);
                getPreferenceScreen().addPreference(mAddPreference);
                setProgressBarVisible(false);
            }
            if (mScanMenuItem != null) {
                mScanMenuItem.setEnabled(true);
            }
            break;

        case WifiManager.WIFI_STATE_ENABLING:
            //正在打开Wifi
            getPreferenceScreen().removeAll();
            setProgressBarVisible(true);
            break;

        case WifiManager.WIFI_STATE_DISABLING:
            //正在关闭wifi
            addMessagePreference(R.string.wifi_stopping);
            setProgressBarVisible(true);
            break;

        case WifiManager.WIFI_STATE_DISABLED:
            //Wifi已关闭, 添加空界面
            setOffMessage();
            setProgressBarVisible(false);
            if (mScanMenuItem != null) {
                mScanMenuItem.setEnabled(false);
            }
            break;
    }
}
```

```
//点击Preference
@Override
public boolean onPreferenceTreeClick(Preference preference) {
    if (preference instanceof LongPressAccessPointPreference) {
        mSelectedAccessPoint = ((LongPressAccessPointPreference) preference).getAccessPoint();
        if (mSelectedAccessPoint == null) {
            return false;
        }
        /** Bypass dialog for unsecured, unsaved, and inactive networks */
        if (mSelectedAccessPoint.getSecurity() == AccessPoint.SECURITY_NONE &&
                !mSelectedAccessPoint.isSaved() && !mSelectedAccessPoint.isActive()) {
            //如果是安全性为无的热点，即公共热点时直接连接
            mSelectedAccessPoint.generateOpenNetworkConfig();
            connect(mSelectedAccessPoint.getConfig());
        } else if (mSelectedAccessPoint.isSaved()) {
            //已保存的网络则显示连接的dialog
            showDialog(mSelectedAccessPoint, WifiConfigUiBase.MODE_VIEW);
        } else {
            //其他普通则需要输入密码
            showDialog(mSelectedAccessPoint, WifiConfigUiBase.MODE_CONNECT);
        }
    } else if (preference == mAddPreference) {
        onAddNetworkPressed();
    } else {
        return super.onPreferenceTreeClick(preference);
    }
    return true;
}
```
```
//长按Preference
@Override
public void onCreateContextMenu(ContextMenu menu, View view, ContextMenuInfo info) {
    Preference preference = (Preference) view.getTag();
    
    if (preference instanceof LongPressAccessPointPreference) {
        mSelectedAccessPoint =
                ((LongPressAccessPointPreference) preference).getAccessPoint();
        //设置dialog的title
        menu.setHeaderTitle(mSelectedAccessPoint.getSsid());
        //如果是可连接的，则添加连接的项
        if (mSelectedAccessPoint.isConnectable()) {
            menu.add(Menu.NONE, MENU_ID_CONNECT, 0, R.string.wifi_menu_connect);
        }

        WifiConfiguration config = mSelectedAccessPoint.getConfig();
        // Some configs are ineditable
        if (isEditabilityLockedDown(getActivity(), config)) {
            return;
        }
        //判断是否是已保存的网络，或者是之前短暂连接过的网络，添加取消保存项
        if (mSelectedAccessPoint.isSaved() || mSelectedAccessPoint.isEphemeral()) {
            // Allow forgetting a network if either the network is saved or ephemerally
            // connected. (In the latter case, "forget" blacklists the network so it won't
            // be used again, ephemerally).
            menu.add(Menu.NONE, MENU_ID_FORGET, 0, R.string.wifi_menu_forget);
        }
        //如果是已保存的网络，添加修改网络项
        if (mSelectedAccessPoint.isSaved()) {
            menu.add(Menu.NONE, MENU_ID_MODIFY, 0, R.string.wifi_menu_modify);
            NfcAdapter nfcAdapter = NfcAdapter.getDefaultAdapter(getActivity());
            if (nfcAdapter != null && nfcAdapter.isEnabled() &&
                    mSelectedAccessPoint.getSecurity() != AccessPoint.SECURITY_NONE) {
                // Only allow writing of NFC tags for password-protected networks.
                menu.add(Menu.NONE, MENU_ID_WRITE_NFC, 0, R.string.wifi_menu_write_to_nfc);
            }
        }
    }
}
```

# Wifi连接过程的
涉及的类
1. WifiSettings.java,主界面
2. WifiDialog.java, 连接的Dialog
3. WifiConfigController.java, Dialog界面显示管理类
## 1. 从点击Preference到显示dialog
如回调方法onPreferenceTreeClick方法中，showDialog(mSelectedAccessPoint, WifiConfigUiBase.MODE_CONNECT);
这个方法就是显示dialog的
```
//WifiSettings.java
private void showDialog(AccessPoint accessPoint, int dialogMode) {
    //访客模式下要经过主人同意
    if (accessPoint != null) {
        WifiConfiguration config = accessPoint.getConfig();
        if (isEditabilityLockedDown(getActivity(), config) && accessPoint.isActive()) {
            RestrictedLockUtils.sendShowAdminSupportDetailsIntent(getActivity(),
                    RestrictedLockUtils.getDeviceOwner(getActivity()));
            return;
        }
    }

    if (mDialog != null) {
        removeDialog(WIFI_DIALOG_ID);
        mDialog = null;
    }
    //进行赋值
    // Save the access point and edit mode
    mDlgAccessPoint = accessPoint;
    mDialogMode = dialogMode;
    //调用基类的showDialog方法，最后会回调子类的onCreateDialog
    showDialog(WIFI_DIALOG_ID);
}
```
```
//WifiSettings.java
@Override
public Dialog onCreateDialog(int dialogId) {
    switch (dialogId) {
        case WIFI_DIALOG_ID:
            AccessPoint ap = mDlgAccessPoint; // For manual launch
            //转屏重新获取dialog
            if (ap == null) { // For re-launch from saved state
                if (mAccessPointSavedState != null) {
                    ap = new AccessPoint(getActivity(), mAccessPointSavedState);
                    // For repeated orientation changes
                    mDlgAccessPoint = ap;
                    // Reset the saved access point data
                    mAccessPointSavedState = null;
                }
            }
            //获取选中的dialog,如果没有则被认为是添加网络
            // If it's null, fine, it's for Add Network
            mSelectedAccessPoint = ap;
            //创建dialog，并会在基类中调用show方法
            //params1: Context
            //params2: WifiDialogListener, 用来回调底部按钮POSITIVE, CANCELM, NEUTRAL的点击事件
            //params3: AccessPoint, 热点信息的类
            //params4: 显示的模式， WifiConfigUiBase.MODE_CONNECT
            //params5: 是否隐藏Dialog的POSITIVE按钮
            mDialog = new WifiDialog(getActivity(), this, ap, mDialogMode,
                    /* no hide submit/connect */ false);
            return mDialog;
        //以下没用过，暂时可以不看
        case WPS_PBC_DIALOG_ID:
            return new WpsDialog(getActivity(), WpsInfo.PBC);
        case WPS_PIN_DIALOG_ID:
            return new WpsDialog(getActivity(), WpsInfo.DISPLAY);
        case WRITE_NFC_DIALOG_ID:
            if (mSelectedAccessPoint != null) {
                mWifiToNfcDialog = new WriteWifiConfigToNfcDialog(
                        getActivity(), mSelectedAccessPoint.getConfig().networkId,
                        mSelectedAccessPoint.getSecurity(),
                        mWifiManager);
            } else if (mWifiNfcDialogSavedState != null) {
                mWifiToNfcDialog = new WriteWifiConfigToNfcDialog(
                        getActivity(), mWifiNfcDialogSavedState, mWifiManager);
            }

            return mWifiToNfcDialog;
    }
    return super.onCreateDialog(dialogId);
}
```

```
//WifiDialog.java
//初始化界面
public WifiDialog(Context context, WifiDialogListener listener, AccessPoint accessPoint,
        int mode, boolean hideSubmitButton) {
    this(context, listener, accessPoint, mode);
    mHideSubmitButton = hideSubmitButton;
}

public WifiDialog(Context context, WifiDialogListener listener, AccessPoint accessPoint,
        int mode) {
    super(context);
    //Dialog的模式
    mMode = mode;
    //监听方法，连接、取消保存的回调借口
    mListener = listener;
    //AccessPoint,存储了Wifi的信息
    mAccessPoint = accessPoint;
    mHideSubmitButton = false;
}

@Override
protected void onCreate(Bundle savedInstanceState) {
    mView = getLayoutInflater().inflate(R.layout.wifi_dialog, null);
    setView(mView);
    setInverseBackgroundForced(true);
    //初始化WifiConfigController类，这个是管理界面显示哪些的类
    //params1: WifiConfigUiBase接口
    //params2: 要显示的View
    //params3: AccessPoint, 热点的信息
    //params4: 显示的模式, WifiConfigUiBase.MODE_CONNECT
    mController = new WifiConfigController(this, mView, mAccessPoint, mMode);
    super.onCreate(savedInstanceState);

    //显示或隐藏提交的类
    if (mHideSubmitButton) {
        mController.hideSubmitButton();
    } else {
        /* During creation, the submit button can be unavailable to determine
            * visibility. Right after creation, update button visibility */
        mController.enableSubmitIfAppropriate();
    }

    if (mAccessPoint == null) {
        mController.hideForgetButton();
    }
}
```

```
//WifiConfigController.java
public WifiConfigController(WifiConfigUiBase parent, View view, AccessPoint accessPoint,
        int mode) {
    mConfigUi = parent;

    mView = view;
    mAccessPoint = accessPoint;
    //Wifi的安全行，AccessPoint.SECURITY_NONE
    mAccessPointSecurity = (accessPoint == null) ? AccessPoint.SECURITY_NONE :
            accessPoint.getSecurity();
    mMode = mode;

    mTextViewChangedHandler = new Handler();
    mContext = mConfigUi.getContext();
    final Resources res = mContext.getResources();

    mLevels = res.getStringArray(R.array.wifi_signal);
    //阶段二密码的Adapter
    mPhase2PeapAdapter = new ArrayAdapter<String>(
        mContext, android.R.layout.simple_spinner_item,
        res.getStringArray(R.array.wifi_peap_phase2_entries));
    mPhase2PeapAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);

    mPhase2FullAdapter = new ArrayAdapter<String>(
            mContext, android.R.layout.simple_spinner_item,
            res.getStringArray(R.array.wifi_phase2_entries));
    mPhase2FullAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);

    mUnspecifiedCertString = mContext.getString(R.string.wifi_unspecified);
    mMultipleCertSetString = mContext.getString(R.string.wifi_multiple_cert_added);
    mUseSystemCertsString = mContext.getString(R.string.wifi_use_system_certs);
    mDoNotProvideEapUserCertString =
        mContext.getString(R.string.wifi_do_not_provide_eap_user_cert);
    mDoNotValidateEapServerString =
        mContext.getString(R.string.wifi_do_not_validate_eap_server);
    //Ip设置下拉列表
    mIpSettingsSpinner = (Spinner) mView.findViewById(R.id.ip_settings);
    mIpSettingsSpinner.setOnItemSelectedListener(this);
    //代理设置下拉列表
    mProxySettingsSpinner = (Spinner) mView.findViewById(R.id.proxy_settings);
    mProxySettingsSpinner.setOnItemSelectedListener(this);
    mSharedCheckBox = (CheckBox) mView.findViewById(R.id.shared);

    if (mAccessPoint == null) { // new network
        //添加网络显示的界面
        mConfigUi.setTitle(R.string.wifi_add_network);

        mSsidView = (TextView) mView.findViewById(R.id.ssid);
        mSsidView.addTextChangedListener(this);
        mSecuritySpinner = ((Spinner) mView.findViewById(R.id.security));
        mSecuritySpinner.setOnItemSelectedListener(this);
        mView.findViewById(R.id.type).setVisibility(View.VISIBLE);

        showIpConfigFields();
        showProxyFields();
        mView.findViewById(R.id.wifi_advanced_toggle).setVisibility(View.VISIBLE);
        ((CheckBox) mView.findViewById(R.id.wifi_advanced_togglebox))
                .setOnCheckedChangeListener(this);

        mConfigUi.setSubmitButton(res.getString(R.string.wifi_save));
    } else {
        mConfigUi.setTitle(mAccessPoint.getSsid());

        ViewGroup group = (ViewGroup) mView.findViewById(R.id.info);

        boolean showAdvancedFields = false;
        if (mAccessPoint.isSaved()) {
            //以保存的网络显示网络的信息，
            WifiConfiguration config = mAccessPoint.getConfig();
            if (config.getIpAssignment() == IpAssignment.STATIC) {
                mIpSettingsSpinner.setSelection(STATIC_IP);
                showAdvancedFields = true;
                // Display IP address.
                StaticIpConfiguration staticConfig = config.getStaticIpConfiguration();
                if (staticConfig != null && staticConfig.ipAddress != null) {
                    addRow(group, R.string.wifi_ip_address,
                            staticConfig.ipAddress.getAddress().getHostAddress());
                }
            } else {
                mIpSettingsSpinner.setSelection(DHCP);
            }

            mSharedCheckBox.setEnabled(config.shared);
            if (!config.shared) {
                showAdvancedFields = true;
            }

            if (config.getProxySettings() == ProxySettings.STATIC) {
                mProxySettingsSpinner.setSelection(PROXY_STATIC);
                showAdvancedFields = true;
            } else if (config.getProxySettings() == ProxySettings.PAC) {
                mProxySettingsSpinner.setSelection(PROXY_PAC);
                showAdvancedFields = true;
            } else {
                mProxySettingsSpinner.setSelection(PROXY_NONE);
            }
            if (config != null && config.isPasspoint()) {
                addRow(group, R.string.passpoint_label,
                        String.format(mContext.getString(R.string.passpoint_content),
                        config.providerFriendlyName));
            }
        }

        if ((!mAccessPoint.isSaved() && !mAccessPoint.isActive())
                || mMode != WifiConfigUiBase.MODE_VIEW) {
            showSecurityFields();
            showIpConfigFields();
            showProxyFields();
            final CheckBox advancedTogglebox =
                    (CheckBox) mView.findViewById(R.id.wifi_advanced_togglebox);
            mView.findViewById(R.id.wifi_advanced_toggle).setVisibility(View.VISIBLE);
            advancedTogglebox.setOnCheckedChangeListener(this);
            advancedTogglebox.setChecked(showAdvancedFields);
            mView.findViewById(R.id.wifi_advanced_fields)
                    .setVisibility(showAdvancedFields ? View.VISIBLE : View.GONE);
        }

        if (mMode == WifiConfigUiBase.MODE_MODIFY) {
            mConfigUi.setSubmitButton(res.getString(R.string.wifi_save));
        } else if (mMode == WifiConfigUiBase.MODE_CONNECT) {
            mConfigUi.setSubmitButton(res.getString(R.string.wifi_connect));
        } else {
            final DetailedState state = mAccessPoint.getDetailedState();
            final String signalLevel = getSignalString();

            if (state == null && signalLevel != null) {
                mConfigUi.setSubmitButton(res.getString(R.string.wifi_connect));
            } else {
                if (state != null) {
                    boolean isEphemeral = mAccessPoint.isEphemeral();
                    WifiConfiguration config = mAccessPoint.getConfig();
                    String providerFriendlyName = null;
                    if (config != null && config.isPasspoint()) {
                        providerFriendlyName = config.providerFriendlyName;
                    }
                    String summary = AccessPoint.getSummary(
                            mConfigUi.getContext(), state, isEphemeral, providerFriendlyName);
                    addRow(group, R.string.wifi_status, summary);
                }

                if (signalLevel != null) {
                    addRow(group, R.string.wifi_signal, signalLevel);
                }

                WifiInfo info = mAccessPoint.getInfo();
                if (info != null && info.getLinkSpeed() != -1) {
                    addRow(group, R.string.wifi_speed, String.format(
                            res.getString(R.string.link_speed), info.getLinkSpeed()));
                }

                if (info != null && info.getFrequency() != -1) {
                    final int frequency = info.getFrequency();
                    String band = null;

                    if (frequency >= AccessPoint.LOWER_FREQ_24GHZ
                            && frequency < AccessPoint.HIGHER_FREQ_24GHZ) {
                        band = res.getString(R.string.wifi_band_24ghz);
                    } else if (frequency >= AccessPoint.LOWER_FREQ_5GHZ
                            && frequency < AccessPoint.HIGHER_FREQ_5GHZ) {
                        band = res.getString(R.string.wifi_band_5ghz);
                    } else {
                        Log.e(TAG, "Unexpected frequency " + frequency);
                    }
                    if (band != null) {
                        addRow(group, R.string.wifi_frequency, band);
                    }
                }

                addRow(group, R.string.wifi_security, mAccessPoint.getSecurityString(false));
                mView.findViewById(R.id.ip_fields).setVisibility(View.GONE);
            }
            if (mAccessPoint.isSaved() || mAccessPoint.isActive()) {
                mConfigUi.setForgetButton(res.getString(R.string.wifi_forget));
            }
        }
    }

    final UserManager userManager =
            (UserManager) mContext.getSystemService(Context.USER_SERVICE);
    if (!userManager.isSplitSystemUser()) {
        mSharedCheckBox.setVisibility(View.GONE);
    }

    mConfigUi.setCancelButton(res.getString(R.string.wifi_cancel));
    if (mConfigUi.getSubmitButton() != null) {
        enableSubmitIfAppropriate();
    }
}
```



