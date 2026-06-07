<template>
  <!-- 加密弹窗 -->
  <div v-if="showEncryptDialog" class="modal-mask">
    <div class="modal">
      <div class="modal-header">
        <div>
          <h3>数据加密</h3>
          <p>输入需要保护的数据，并提供加密公钥，系统将自动完成加密处理。</p>
        </div>
      </div>
      <div class="modal-body">
        <div class="form-field">
          <label>待加密文本</label>
          <textarea v-model="plainText" rows="4" placeholder="请输入需要加密的文本数据"></textarea>
        </div>
        <div class="form-field">
          <label>加密公钥</label>
          <textarea v-model="publicKey" rows="3" placeholder="用于加密数据，只有持有对应私钥的人才能解密。"></textarea>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn-secondary" @click="closeEncryptDialog">取消</button>
        <button class="btn-primary" @click="handleEncrypt">加密</button>
      </div>
    </div>
  </div>


  <!-- 解密弹窗 -->
  <div v-if="showDecryptDialog" class="modal-mask">
    <div class="modal">
      <div class="modal-header">
        <div>
          <h3>数据解密</h3>
          <p>请输入对应私钥，系统将自动验证并解密当前密文。</p>
        </div>
      </div>
      <div class="modal-body">
        <div class="form-field">
          <label>解密私钥</label>
          <textarea v-model="privateKey" rows="3" placeholder="请输入SM2私钥（64位十六进制字符串）"></textarea>
        </div>
      </div>
      <label>解密结果</label>
      <textarea v-model="decryptedText" rows="5" readonly placeholder="解密后的明文将显示在此处"></textarea>
      <div class="modal-footer">
        <button class="btn-secondary" @click="closeDecryptDialog">取消</button>
        <button class="btn-primary" @click="handleDecrypt">解密</button>
      </div>
    </div>
  </div>

  <div class="crypto-page">
    <h2>国密混合加密工具</h2>

    <!-- Hero -->
    <section class="hero-card">
      <div class="hero-left">
        <div class="hero-badge">国密算法安全中心</div>
        <h1>国密加解密工具</h1>
        <p>采用国密算法对敏感数据进行加密保护，支持加密、完整性校验和安全解密。</p>
      </div>
      <div class="hero-actions">
        <button class="btn-primary" @click="openEncryptDialog">数据加密</button>
        <button class="btn-secondary" @click="openDecryptDialog">数据解密</button>
      </div>
    </section>

    <!-- SM2 密钥 -->
    <!-- <div class="card">
      <div class="card-header">
        <div>
          <h3>SM2 密钥</h3>
          <p class="card-desc">公钥用于加密，私钥用于解密</p>
        </div>
        <button class="btn-ghost" @click="generateKeyPair">生成测试公私钥</button>
      </div>
      <label>SM2 公钥</label>
      <textarea v-model="publicKey" rows="3" placeholder="请输入 SM2 公钥，例如 04 开头的 hex 公钥"></textarea>
      <label>SM2 私钥</label>
      <textarea v-model="privateKey" rows="2" placeholder="请输入 SM2 私钥，64位 hex"></textarea>
    </div> -->

    <!-- 密文数据 -->
    <div class="card">
      <div class="card-header">
        <div>
          <h3>密文数据</h3>
          <p class="card-desc">加解密过程中生成的数据</p>
        </div>
      </div>

      <div class="stat-row">
        <div class="stat-card">
          <div class="stat-top">
            <span class="stat-label">
              <i class="ti ti-clock" aria-hidden="true"></i>加密时间
            </span>
            <span class="stat-tag tag-iv">encryptTime</span>
          </div>
          <template v-if="formattedEncryptTime">
            <div class="stat-value">{{ formattedEncryptTime.date }}</div>
            <div class="stat-sub">{{ formattedEncryptTime.time }}</div>
          </template>
          <div v-else class="stat-empty">尚未生成</div>
        </div>

        <div class="stat-card">
          <div class="stat-top">
            <span class="stat-label">
              <i class="ti ti-eye" aria-hidden="true"></i>最近查看
            </span>
            <span class="stat-tag tag-mac">recentRead</span>
          </div>
          <!-- lastViewTime 同理 -->
          <template v-if="formattedLastViewTime">
            <div class="stat-value">{{ formattedLastViewTime.date }}</div>
            <div class="stat-sub">{{ formattedLastViewTime.time }}</div>
          </template>
          <div v-else class="stat-empty">尚未生成</div>
        </div>

        <div class="stat-card">
          <div class="stat-top">
            <span class="stat-label">
              <i class="ti ti-chart-bar" aria-hidden="true"></i>查看次数
            </span>
            <span class="stat-tag tag-count">COUNT</span>
          </div>
          <div class="stat-value count-value">{{ readCount || 0 }}</div>
          <div class="stat-sub">累计访问</div>
        </div>
      </div>


      <div class="readonly-field">
        <div class="readonly-header">
          <div class="readonly-meta">
            <label>encryptedKey</label>
            <p>会话密钥密文</p>
          </div>
          <span class="readonly-tag tag-sm2">SM2</span>
        </div>
        <pre class="readonly-code">{{ encryptedKey || '尚未生成' }}</pre>
      </div>

      <div class="readonly-grid">
        <div class="readonly-field">
          <div class="readonly-header">
            <div class="readonly-meta">
              <label>iv</label>
              <p>随机向量（IV）</p>
            </div>
            <span class="readonly-tag tag-iv">IV</span>
          </div>
          <pre class="readonly-code">{{ iv || '尚未生成' }}</pre>
        </div>

        <div class="readonly-field">
          <div class="readonly-header">
            <div class="readonly-meta">
              <label>tag</label>
              <p>完整性校验码</p>
            </div>
            <span class="readonly-tag tag-mac">MAC</span>
          </div>
          <pre class="readonly-code">{{ tag || '尚未生成' }}</pre>
        </div>
      </div>

      <div class="readonly-field">
        <div class="readonly-header">
          <div class="readonly-meta">
            <label>ciphertext</label>
            <p>加密数据</p>
          </div>
          <span class="readonly-tag tag-sm4">SM4</span>
        </div>
        <pre class="readonly-code large">{{ ciphertext || '尚未生成' }}</pre>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      showEncryptDialog: false,
      showDecryptDialog: false,
      publicKey: '',
      privateKey: '',
      plainText: '',
      cipherText: '',
      decryptedText: '',
      encryptTime: null,
      lastViewTime: null,
      readCount: 0,
      // 加密结果展示
      alg: '',
      sm2CipherMode: '',
      sm4Mode: '',
      mac: '',
      encryptedKey: '',
      iv: '',
      ciphertext: '',
      tag: ''
    }
  },

  mounted() {
    this.loadAllScripts()
      .then(() => {
        this.scriptsLoaded = true
        console.log('所有 JS 加载完成')

        // 加载完成后可以直接使用
        console.log(window.A)
        console.log(window.B)
      })
      .catch(err => {
        console.error(err)
        alert('JS 加载失败：' + err.message)
      })
  },
  computed: {
    formattedEncryptTime() {
      if (!this.encryptTime) return null
      const d = new Date(this.encryptTime)
      return {
        date: d.toLocaleDateString('zh-CN', { year: 'numeric', month: '2-digit', day: '2-digit' }),
        time: d.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
      }
    },
    formattedLastViewTime() {
      if (!this.lastViewTime) return null
      const d = new Date(this.lastViewTime)
      return {
        date: d.toLocaleDateString('zh-CN', { year: 'numeric', month: '2-digit', day: '2-digit' }),
        time: d.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
      }
    }
  },
  methods: {
    loadScript(src, globalName) {
      return new Promise((resolve, reject) => {
        // 如果已经存在，就不重复加载
        if (globalName && window[globalName]) {
          resolve(window[globalName])
          return
        }

        // 如果页面里已经有这个 script，也不重复插入
        const oldScript = document.querySelector(`script[src="${src}"]`)

        if (oldScript) {
          oldScript.onload = () => {
            resolve(globalName ? window[globalName] : true)
          }

          oldScript.onerror = () => {
            reject(new Error(src + ' 加载失败'))
          }

          return
        }

        const script = document.createElement('script')
        script.src = src
        script.async = false

        script.onload = () => {
          if (globalName && !window[globalName]) {
            reject(new Error(src + ' 已加载，但 window.' + globalName + ' 不存在'))
            return
          }

          resolve(globalName ? window[globalName] : true)
        }

        script.onerror = () => {
          reject(new Error(src + ' 加载失败'))
        }

        document.head.appendChild(script)
      })
    },

    async loadAllScripts() {
      // 按顺序加载，适合后面的 JS 依赖前面的 JS
      await this.loadScript('./lib/sm2.min.js', 'sm2'),
        await this.loadScript('./lib/sm3.min.js', 'sm3'),
        await this.loadScript('./lib/sm4.min.js', 'sm4')
    },


    // Sm2\3\4 联合加密流程
    checkSMReady() {
      if (!window.sm2 || !window.sm3 || !window.sm4) {
        throw new Error('SM2/SM3/SM4 没有加载完成')
      }

      return {
        sm2: window.sm2,
        sm3: window.sm3,
        sm4: window.sm4
      }
    },

    /**
     * 不依赖 window.crypto 的随机 hex 生成
     *
     */
    randomHexWithoutCrypto(byteLength) {
      const { sm2, sm3 } = this.checkSMReady()

      let result = ''
      let counter = 0

      while (result.length < byteLength * 2) {
        const keypair = sm2.generateKeyPairHex()

        const seed = [
          keypair.privateKey,
          keypair.publicKey,
          String(Date.now()),
          String(counter++),
          String(Math.random())
        ].join('|')

        result += sm3(seed)
      }

      return result.slice(0, byteLength * 2)
    },

    /**
     * 固定时间比较，减少 tag 对比时的信息泄露
     */
    safeEqualHex(a, b) {
      if (!a || !b || a.length !== b.length) {
        return false
      }

      let diff = 0

      for (let i = 0; i < a.length; i++) {
        diff |= a.charCodeAt(i) ^ b.charCodeAt(i)
      }

      return diff === 0
    },

    /**
     * SM3-HMAC
     */
    sm3Hmac(data, key) {
      const { sm3 } = this.checkSMReady()

      return sm3(data, {
        key: key
      })
    },

    /**
     * 生成 SM2 公私钥对
     */
    generateSM2KeyPair() {
      const { sm2 } = this.checkSMReady()

      const keypair = sm2.generateKeyPairHex()

      return {
        publicKey: keypair.publicKey,
        privateKey: keypair.privateKey
      }
    },

    //验证公钥是否符合格式化标准
    validateAndNormalizeSM2PublicKey(rawPublicKey) {
      const { sm2 } = this.checkSMReady()

      if (!rawPublicKey) {
        throw new Error('SM2 公钥不能为空')
      }

      const originalKey = String(rawPublicKey).trim()

      if (!originalKey) {
        throw new Error('SM2 公钥不能为空')
      }

      if (
        originalKey.includes('BEGIN PUBLIC KEY') ||
        originalKey.includes('END PUBLIC KEY') ||
        originalKey.includes('BEGIN SM2 PUBLIC KEY')
      ) {
        throw new Error('当前只支持 hex 格式 SM2 公钥，不支持 PEM 格式公钥')
      }

      let normalizedKey = originalKey
        .replace(/\s+/g, '')
        .replace(/^0x/i, '')

      if (!/^[0-9a-fA-F]+$/.test(normalizedKey)) {
        throw new Error('SM2 公钥格式错误：只能包含 0-9、a-f、A-F 的十六进制字符')
      }

      if (normalizedKey.length === 128) {
        normalizedKey = '04' + normalizedKey
      }

      if (normalizedKey.length !== 130) {
        throw new Error('SM2 公钥长度错误：应为 130 位 hex，或不带 04 前缀的 128 位 hex')
      }

      if (!normalizedKey.startsWith('04')) {
        throw new Error('SM2 公钥格式错误：非压缩公钥应以 04 开头')
      }

      const x = normalizedKey.slice(2, 66)
      const y = normalizedKey.slice(66)

      if (/^0+$/.test(x) || /^0+$/.test(y)) {
        throw new Error('SM2 公钥格式错误：坐标值不能全为 0')
      }

      try {
        const testCipher = sm2.doEncrypt('public-key-test', normalizedKey, 1)

        if (!testCipher) {
          throw new Error()
        }
      } catch (err) {
        throw new Error('SM2 公钥不可用，请检查公钥内容是否正确')
      }

      return rawPublicKey
    },

    /**
     * SM2 + SM4-CBC + SM3-HMAC 加密
     *
     * @param {string} plainText 明文
     * @param {string} publicKey SM2 公钥，hex 格式
     */
    smHybridEncrypt(plainText, publicKey) {
      const { sm2, sm3, sm4 } = this.checkSMReady()

      if (!plainText) {
        throw new Error('明文不能为空')
      }

      this.validateAndNormalizeSM2PublicKey(publicKey)

      // SM2 密文模式：
      // 1 = C1C3C2
      // 0 = C1C2C3
      const cipherMode = 1

      // 随机生成sm4 的秘钥
      const sm4Key = this.randomHexWithoutCrypto(16)

      // SM3-HMAC key，建议和 SM4 key 分开
      const macKey = this.randomHexWithoutCrypto(32)

      // SM4-CBC IV，16 字节 = 32 位 hex
      const iv = this.randomHexWithoutCrypto(16)

      // 1. SM4-CBC 加密正文
      const ciphertext = sm4.encrypt(plainText, sm4Key, {
        mode: 'cbc',
        iv: iv
      })

      // 2. SM3-HMAC 生成 tag，防止密文被篡改
      const alg = 'SM2+SM4-CBC+SM3-HMAC'
      const macData = [
        alg,
        'C1C3C2',
        iv,
        ciphertext
      ].join('|')

      const tag = sm3(macData, {
        key: macKey
      })

      // 3. SM2 加密密钥材料
      const keyPayload = JSON.stringify({
        sm4Key: sm4Key,
        macKey: macKey
      })

      const encryptedKey = sm2.doEncrypt(
        keyPayload,
        publicKey,
        cipherMode
      )

      // 4. 返回完整密文包
      return {
        encryptTime: new Date(),
        readCount: 0,
        alg: alg,
        sm2CipherMode: 'C1C3C2',
        sm4Mode: 'CBC',
        mac: 'SM3-HMAC',
        encryptedKey: encryptedKey,
        iv: iv,
        ciphertext: ciphertext,
        tag: tag
      }
    },


    /**
     * SM2 + SM4-CBC + SM3-HMAC 解密
     *
     * @param {object|string} payload 加密结果对象，或 JSON 字符串
     * @param {string} privateKey SM2 私钥，hex 格式
     */
    smHybridDecrypt(payload, privateKey) {
      const { sm2, sm3, sm4 } = this.checkSMReady()

      if (!payload) {
        throw new Error('密文不能为空')
      }

      if (!privateKey) {
        throw new Error('SM2 私钥不能为空')
      }

      // 1. 解析密文 JSON
      if (typeof payload === 'string') {
        try {
          payload = JSON.parse(payload)
        } catch (err) {
          throw new Error('密文 JSON 格式错误，请检查是否是完整的 JSON 字符串')
        }
      }

      // 2. 校验密文字段
      const requiredFields = [
        'encryptedKey',
        'iv',
        'ciphertext',
        'tag'
      ]

      for (const field of requiredFields) {
        if (!payload[field]) {
          throw new Error(`密文字段缺失：${field}`)
        }
      }

      if (!payload.alg) {
        payload.alg = 'SM2+SM4-CBC+SM3-HMAC'
      }

      if (!payload.sm2CipherMode) {
        payload.sm2CipherMode = 'C1C3C2'
      }

      const cipherMode = payload.sm2CipherMode === 'C1C2C3' ? 0 : 1

      let keyPayloadText = ''

      // 3. SM2 私钥解密密钥材料
      try {
        keyPayloadText = sm2.doDecrypt(
          payload.encryptedKey,
          privateKey,
          cipherMode
        )
      } catch (err) {
        throw new Error('SM2 解密 encryptedKey 失败，请检查私钥、密文模式或 encryptedKey 是否正确')
      }

      if (!keyPayloadText) {
        throw new Error('SM2 解密密钥失败，可能是私钥错误或 encryptedKey 被篡改')
      }

      let keyPayload = null

      // 4. 解析 SM2 解密出来的密钥材料
      try {
        keyPayload = JSON.parse(keyPayloadText)
      } catch (err) {
        throw new Error('SM2 解密成功，但密钥材料不是合法 JSON，请检查 encryptedKey 是否由当前方案生成')
      }

      const sm4Key = keyPayload.sm4Key
      const macKey = keyPayload.macKey

      if (!sm4Key) {
        throw new Error('密钥材料缺失：sm4Key')
      }

      if (!macKey) {
        throw new Error('密钥材料缺失：macKey')
      }

      // 5. 校验 SM3-HMAC tag
      const macData = [
        payload.alg,
        payload.sm2CipherMode,
        payload.iv,
        payload.ciphertext
      ].join('|')

      let expectedTag = ''

      try {
        expectedTag = sm3(macData, {
          key: macKey
        })
      } catch (err) {
        throw new Error('SM3-HMAC 计算失败，请检查 macKey 或密文数据')
      }

      if (!this.safeEqualHex(expectedTag, payload.tag)) {
        throw new Error('SM3-HMAC 校验失败，密文、iv、tag 或 encryptedKey 可能被篡改')
      }

      let plainText = ''

      // 6. tag 校验通过后，再 SM4-CBC 解密
      try {
        plainText = sm4.decrypt(
          payload.ciphertext,
          sm4Key,
          {
            mode: 'cbc',
            iv: payload.iv
          }
        )
      } catch (err) {
        throw new Error('SM4-CBC 解密失败，请检查 sm4Key、iv 或 ciphertext 是否正确')
      }

      if (!plainText) {
        throw new Error('SM4-CBC 解密结果为空，请检查密文内容是否正确')
      }

      return plainText
    },

    generateKeyPair() {
      const keypair = sm2.generateKeyPairHex()
      this.privateKey = keypair.privateKey
      this.publicKey = keypair.publicKey

    },
    // 加密处理函数
    handleEncrypt() {

      try {
        let encryptJson = this.smHybridEncrypt(this.plainText, this.publicKey)
        console.log("encryptJson: ", encryptJson)
        this.cipherPayload = encryptJson
        // 将加密参数通过JSON 赋值
        this.alg = encryptJson.alg
        this.sm2CipherMode = encryptJson.sm2CipherMode
        this.sm4Mode = encryptJson.sm4Mode
        this.mac = encryptJson.mac
        this.encryptedKey = encryptJson.encryptedKey
        this.iv = encryptJson.iv
        this.ciphertext = encryptJson.ciphertext
        this.tag = encryptJson.tag
        this.encryptTime = encryptJson.encryptTime
        this.readCount = encryptJson.readCount

        this.closeEncryptDialog()
        //清空最近查看时间及次数
        this.lastViewTime = null
        this.readCount = 0
      } catch (err) {
        console.error(err)
        alert('加密失败：' + err.message)
      }
    },
    // 解密处理函数
    handleDecrypt() {
      try {
        //将加密参数转为JSON传参
        let cipherPayload = {
          alg: this.alg,
          sm2CipherMode: this.sm2CipherMode,
          sm4Mode: this.sm4Mode,
          mac: this.mac,
          encryptedKey: this.encryptedKey,
          iv: this.iv,
          ciphertext: this.ciphertext,
          tag: this.tag
        }
        let decryptJson = this.smHybridDecrypt(cipherPayload, this.privateKey)
        this.decryptedText = decryptJson
        // 更新查看时间和次数
        this.lastViewTime = new Date()
        this.readCount++

      } catch (err) {
        console.error(err)
        alert('解密失败：' + err.message)
      }

    },
    // 打开加密弹窗
    openEncryptDialog() {
      this.showEncryptDialog = true
    },

    closeEncryptDialog() {
      this.showEncryptDialog = false
    },
    // 打开解密弹窗
    openDecryptDialog() {
      this.showDecryptDialog = true
    },

    closeDecryptDialog() {
      this.showDecryptDialog = false
      this.decryptedText = ''
      this.privateKey = ''
    },

  }

}
</script>

<style scoped>
/* ── 页面容器 ── */
.crypto-page {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
  padding: clamp(16px, 3vw, 32px);
  box-sizing: border-box;
}

h2 {
  font-size: 18px;
  font-weight: 500;
  color: var(--color-text-primary, #111);
  margin-bottom: 20px;
}

/* ── 通用卡片 ── */
.card {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: clamp(16px, 2vw, 24px);
  margin-bottom: 16px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 4px;
}

.card h3 {
  font-size: 15px;
  font-weight: 600;
  color: #0f172a;
  margin: 0 0 2px;
}

.card-desc {
  font-size: 13px;
  color: #64748b;
  margin: 0;
}

/* ── 表单元素 ── */
label {
  display: block;
  font-size: 13px;
  color: #475569;
  margin: 14px 0 5px;
  font-weight: 500;
}

textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 10px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #f8fafc;
  font-family: Consolas, Monaco, monospace;
  font-size: 13px;
  color: #334155;
  resize: vertical;
  line-height: 1.6;
  transition: border-color 0.15s;
}

textarea:focus {
  outline: none;
  border-color: #93c5fd;
  background: #fff;
}

textarea[readonly] {
  background: #f1f5f9;
  color: #64748b;
}

/* ── 按钮 ── */
.btn-primary {
  padding: 9px 20px;
  border-radius: 8px;
  background: #2563eb;
  border: none;
  color: #fff;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.15s;
}

.btn-primary:hover {
  background: #1d4ed8;
}

.btn-secondary {
  padding: 9px 20px;
  border-radius: 8px;
  background: #fff;
  border: 1px solid #e2e8f0;
  color: #374151;
  font-size: 14px;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.15s;
}

.btn-secondary:hover {
  background: #f1f5f9;
}

.btn-ghost {
  padding: 7px 14px;
  border-radius: 8px;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #64748b;
  font-size: 13px;
  cursor: pointer;
  white-space: nowrap;
  flex-shrink: 0;
}

.btn-ghost:hover {
  background: #e2e8f0;
}

/* ── Hero 卡片 ── */
.hero-card {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 20px;
  align-items: center;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  padding: clamp(20px, 3vw, 28px);
  margin-bottom: 16px;
}

.hero-badge {
  display: inline-block;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: #1d4ed8;
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  padding: 3px 10px;
  border-radius: 999px;
  margin-bottom: 10px;
}

.hero-left h1 {
  font-size: 22px;
  font-weight: 600;
  color: #0f172a;
  margin: 0 0 6px;
}

.hero-left p {
  font-size: 14px;
  color: #64748b;
  line-height: 1.65;
  margin: 0;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* ── 密文展示区 ── */
.readonly-field {
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  overflow: hidden;
  margin-top: 14px;
}

.readonly-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  padding: 12px 16px;
  background: #f8fafc;
  border-bottom: 1px solid #e5e7eb;
}

.readonly-meta label {
  font-size: 14px;
  font-weight: 600;
  color: #0f172a;
  margin: 0;
}

.readonly-meta p {
  font-size: 12px;
  color: #94a3b8;
  margin: 3px 0 0;
}

.readonly-tag {
  flex-shrink: 0;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
  white-space: nowrap;
  align-self: flex-start;
}

.tag-sm2 {
  background: #eff6ff;
  color: #1d4ed8;
  border: 1px solid #bfdbfe;
}

.tag-iv {
  background: #f0fdf4;
  color: #15803d;
  border: 1px solid #bbf7d0;
}

.tag-mac {
  background: #fffbeb;
  color: #92400e;
  border: 1px solid #fde68a;
}

.tag-sm4 {
  background: #f5f3ff;
  color: #6d28d9;
  border: 1px solid #ddd6fe;
}

.readonly-code {
  margin: 0;
  padding: 14px 16px;
  min-height: 80px;
  max-height: 220px;
  overflow: auto;
  white-space: pre-wrap;
  word-break: break-all;
  font-family: Consolas, Monaco, monospace;
  font-size: 13px;
  line-height: 1.7;
  color: #475569;
  background: #fff;
}

.readonly-code.large {
  min-height: 140px;
  max-height: 320px;
}

.readonly-code::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

.readonly-code::-webkit-scrollbar-thumb {
  border-radius: 999px;
  background: #cbd5e1;
}

.readonly-code::-webkit-scrollbar-track {
  background: #f8fafc;
}

.readonly-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  margin-top: 14px;
}

/* ── 弹窗 ── */
.modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 16px;
}

.modal {
  background: #fff;
  border-radius: 14px;
  border: 1px solid #e5e7eb;
  width: 100%;
  max-width: 520px;
  padding: clamp(20px, 3vw, 28px);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  margin-bottom: 20px;
}

.modal-kicker {
  display: inline-block;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.06em;
  color: #1d4ed8;
  background: #eff6ff;
  border: 1px solid #bfdbfe;
  padding: 3px 10px;
  border-radius: 999px;
  margin-bottom: 8px;
}

.modal-header h3 {
  font-size: 16px;
  font-weight: 600;
  color: #0f172a;
  margin: 0 0 4px;
}

.modal-header p {
  font-size: 13px;
  color: #64748b;
  margin: 0;
  line-height: 1.55;
}

.close-btn {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  background: #f8fafc;
  color: #64748b;
  font-size: 18px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  background: #f1f5f9;
}

.form-field {
  margin-bottom: 4px;
}

.modal-body label {
  margin-top: 12px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 20px;
}

.stat-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin-top: 14px;
}

.stat-card {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 14px 16px;
}

.stat-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.stat-label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
  color: #64748b;
}

.stat-label i {
  font-size: 15px;
}

.stat-tag {
  font-size: 11px;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 999px;
}

/* 复用你已有的 tag-iv / tag-mac，新增 tag-count */
.tag-count {
  background: #f5f3ff;
  color: #6d28d9;
  border: 1px solid #ddd6fe;
}

.stat-value {
  font-size: 15px;
  font-weight: 500;
  color: #0f172a;
  font-family: Consolas, Monaco, monospace;
  line-height: 1.3;
}

.count-value {
  font-size: 22px;
}

.stat-sub {
  font-size: 11px;
  color: #94a3b8;
  margin-top: 4px;
}

.stat-empty {
  font-size: 13px;
  color: #94a3b8;
  font-style: italic;
}

@media (max-width: 480px) {
  .stat-row {
    grid-template-columns: 1fr;
  }
}

/* ── 响应式 ── */
@media (max-width: 640px) {
  .hero-card {
    grid-template-columns: 1fr;
  }

  .hero-actions {
    flex-direction: row;
  }

  .readonly-grid {
    grid-template-columns: 1fr;
  }

  .card-header {
    flex-wrap: wrap;
  }
}
</style>