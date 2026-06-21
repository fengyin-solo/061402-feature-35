<template>
  <div class="island-container">
    <div class="island-header">
      <h1>🏝️ 海岛生存</h1>
      <p>在荒岛上建立你的生存基地</p>
    </div>

    <div class="island-main">
      <div v-if="currentHint" class="hint-panel">
        <div class="hint-icon">💡</div>
        <div class="hint-content">
          <div class="hint-title">当前提示</div>
          <div class="hint-text">{{ currentHint }}</div>
        </div>
        <div v-if="nextUnlockable" class="hint-next">
          <div class="hint-next-label">下一目标</div>
          <div class="hint-next-name">{{ nextUnlockable.icon }} {{ nextUnlockable.name }}</div>
          <div class="hint-next-desc">{{ nextUnlockable.description }}</div>
          <div class="hint-next-cost" v-if="Object.keys(nextUnlockable.cost).length">
            需要: {{ Object.entries(nextUnlockable.cost).map(([k, v]) => `${v}${resourceNames[k]}`).join(', ') }}
          </div>
        </div>
      </div>

      <div class="stats-panel">
        <div class="stat-card">
          <div class="stat-icon">🍖</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.food }}</div>
            <div class="stat-label">食物</div>
            <div class="stat-modifier" v-if="consumptionModifiers.food !== 0">
              {{ consumptionModifiers.food > 0 ? '+' : '' }}{{ consumptionModifiers.food }}/分钟
            </div>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon">💧</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.water }}</div>
            <div class="stat-label">淡水</div>
            <div class="stat-modifier" v-if="consumptionModifiers.water !== 0">
              {{ consumptionModifiers.water > 0 ? '+' : '' }}{{ consumptionModifiers.water }}/分钟
            </div>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon">🪵</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.wood }}</div>
            <div class="stat-label">木材</div>
            <div class="stat-bonus" v-if="productionBonuses.wood > 0">
              产出 +{{ Math.round((productionBonuses.wood - 1) * 100) }}%
            </div>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon">⛏️</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.stone }}</div>
            <div class="stat-label">石头</div>
            <div class="stat-bonus" v-if="productionBonuses.stone > 0">
              产出 +{{ Math.round((productionBonuses.stone - 1) * 100) }}%
            </div>
          </div>
        </div>
      </div>

      <div class="facilities-panel">
        <h3>🏗️ 设施与工具</h3>
        <div class="facility-grid">
          <div v-for="(facility, key) in facilities" :key="key"
               :class="['facility-card', { unlocked: facility.unlocked, completed: facility.completed, locked: !facility.unlocked }]">
            <div class="facility-icon">{{ facility.icon }}</div>
            <div class="facility-info">
              <div class="facility-name">{{ facility.name }}</div>
              <div class="facility-desc">{{ facility.description }}</div>
              <div class="facility-status">
                <span v-if="facility.completed" class="status-completed">✅ 已完成</span>
                <span v-else-if="!facility.unlocked" class="status-locked">🔒 未解锁</span>
                <span v-else class="status-available">🔓 可建造</span>
              </div>
              <div v-if="!facility.unlocked && facility.requires.length" class="facility-requires">
                需要先完成: {{ facility.requires.map(r => facilities[r]?.name).join('、') }}
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="actions-panel">
        <h3>📋 可执行操作</h3>

        <div class="action-grid">
          <template v-for="(action, key) in availableActions" :key="key">
            <div class="action-card" @click="action.handler"
                 :class="{ disabled: !action.affordable }">
              <div class="action-icon">{{ action.icon }}</div>
              <div class="action-title">{{ action.title }}</div>
              <div class="action-desc">{{ action.desc }}</div>
              <div class="action-time" v-if="action.timeText">耗时: {{ action.timeText }}</div>
              <div class="action-cost" v-if="action.costText">需要: {{ action.costText }}</div>
              <div v-if="action.bonusText && action.bonusText !== ''" class="action-bonus">{{ action.bonusText }}</div>
            </div>
          </template>
        </div>
      </div>
      
      <div class="map-panel">
        <h3>🗺️ 海岛地图</h3>
        <div class="map-container">
          <div class="map-grid">
            <div v-for="(cell, index) in mapGrid" :key="index" 
                 :class="'map-cell ' + cell.type"
                 @click="exploreCell(index)">
              {{ cell.icon }}
            </div>
          </div>
          <div class="map-legend">
            <div class="legend-item">
              <span class="legend-icon">🌳</span>
              <span>森林</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏔️</span>
              <span>山地</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🌊</span>
              <span>海洋</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏠</span>
              <span>营地</span>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <div class="message-log">
      <h3>📜 生存日志</h3>
      <div class="log-list">
        <div v-for="(msg, index) in messageLog" :key="index" class="log-item">
          <span class="log-time">{{ msg.time }}</span>
          <span class="log-content">{{ msg.content }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';

const resourceNames = {
  food: '食物',
  water: '淡水',
  wood: '木材',
  stone: '石头'
};

const resources = ref({
  food: 100,
  water: 100,
  wood: 100,
  stone: 100
});

const messageLog = ref([
  { time: '00:00', content: '你来到了一个荒岛，开始你的生存之旅吧！' }
]);

const mapGrid = ref([
  { type: 'forest', icon: '🌳', explored: true },
  { type: 'forest', icon: '🌳', explored: true },
  { type: 'mountain', icon: '🏔️', explored: false },
  { type: 'ocean', icon: '🌊', explored: false },
  { type: 'camp', icon: '🏠', explored: true },
  { type: 'forest', icon: '🌳', explored: false },
  { type: 'ocean', icon: '🌊', explored: false },
  { type: 'mountain', icon: '🏔️', explored: false },
  { type: 'forest', icon: '🌳', explored: false }
]);

const facilities = reactive({
  shelter: {
    name: '庇护所',
    icon: '🏠',
    description: '安全的住所，减少生存资源消耗（-2食物/分钟，-2淡水/分钟）',
    cost: { wood: 50, stone: 30 },
    buildTime: 300000,
    requires: [],
    unlocked: true,
    completed: false,
    building: false,
    effects: {
      consumption: { food: -2, water: -2 },
      production: {},
      unlocks: ['waterWell', 'farm']
    }
  },
  tools: {
    name: '生存工具',
    icon: '🔨',
    description: '高效的工具，提升采集效率（木材+50%，石头+50%）',
    cost: { wood: 20, stone: 10 },
    buildTime: 120000,
    requires: [],
    unlocked: true,
    completed: false,
    building: false,
    effects: {
      consumption: {},
      production: { wood: 1.5, stone: 1.5 },
      unlocks: ['advancedTools']
    }
  },
  waterWell: {
    name: '水井',
    icon: '🕳️',
    description: '稳定的淡水源，自动产出淡水（+3淡水/分钟）',
    cost: { wood: 30, stone: 60 },
    buildTime: 360000,
    requires: ['shelter'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { water: 3 },
      production: {},
      unlocks: ['irrigation']
    }
  },
  farm: {
    name: '农场',
    icon: '🌾',
    description: '种植作物，自动产出食物（+4食物/分钟）',
    cost: { wood: 80, stone: 20 },
    buildTime: 420000,
    requires: ['shelter'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { food: 4 },
      production: {},
      unlocks: ['greenhouse']
    }
  },
  advancedTools: {
    name: '高级工具',
    icon: '⚒️',
    description: '更精良的工具，大幅提升采集效率（全部资源+30%）',
    cost: { wood: 60, stone: 80 },
    buildTime: 240000,
    requires: ['tools'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: {},
      production: { food: 1.3, water: 1.3, wood: 1.3, stone: 1.3 },
      unlocks: ['quarry', 'lumberMill']
    }
  },
  quarry: {
    name: '采石场',
    icon: '🏔️',
    description: '专业开采设施，自动产出石头（+2石头/分钟）',
    cost: { wood: 100, stone: 150 },
    buildTime: 480000,
    requires: ['advancedTools'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { stone: 2 },
      production: {},
      unlocks: ['fortress']
    }
  },
  lumberMill: {
    name: '伐木场',
    icon: '🪚',
    description: '专业伐木设施，自动产出木材（+3木材/分钟）',
    cost: { wood: 150, stone: 80 },
    buildTime: 480000,
    requires: ['advancedTools'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { wood: 3 },
      production: {},
      unlocks: ['fortress']
    }
  },
  irrigation: {
    name: '灌溉系统',
    icon: '💦',
    description: '连接水井和农场，提升产出（食物+2/分钟，淡水+1/分钟）',
    cost: { wood: 120, stone: 100 },
    buildTime: 360000,
    requires: ['waterWell', 'farm'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { food: 2, water: 1 },
      production: {},
      unlocks: ['greenhouse']
    }
  },
  greenhouse: {
    name: '温室',
    icon: '🌱',
    description: '高科技农业设施（+6食物/分钟，+2淡水/分钟）',
    cost: { wood: 200, stone: 200 },
    buildTime: 600000,
    requires: ['farm', 'irrigation'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { food: 6, water: 2 },
      production: {},
      unlocks: []
    }
  },
  fortress: {
    name: '堡垒',
    icon: '🏰',
    description: '固若金汤的要塞，大幅降低消耗并解锁终极目标',
    cost: { wood: 300, stone: 400 },
    buildTime: 900000,
    requires: ['quarry', 'lumberMill'],
    unlocked: false,
    completed: false,
    building: false,
    effects: {
      consumption: { food: -3, water: -3 },
      production: {},
      unlocks: []
    }
  }
});

const consumptionModifiers = computed(() => {
  const modifiers = { food: 0, water: 0, wood: 0, stone: 0 };
  for (const key of Object.keys(facilities)) {
    const f = facilities[key];
    if (f.completed && f.effects.consumption) {
      for (const [res, val] of Object.entries(f.effects.consumption)) {
        modifiers[res] += val;
      }
    }
  }
  return modifiers;
});

const productionBonuses = computed(() => {
  const bonuses = { food: 1, water: 1, wood: 1, stone: 1 };
  for (const key of Object.keys(facilities)) {
    const f = facilities[key];
    if (f.completed && f.effects.production) {
      for (const [res, val] of Object.entries(f.effects.production)) {
        bonuses[res] *= val;
      }
    }
  }
  return bonuses;
});

const currentHint = computed(() => {
  const completedCount = Object.values(facilities).filter(f => f.completed).length;
  const totalCount = Object.keys(facilities).length;

  if (completedCount === 0) {
    return '你刚来到这座荒岛，首先需要建造【庇护所】来降低生存消耗，同时制作【生存工具】来提高采集效率。先采集一些资源吧！';
  }
  if (completedCount < totalCount / 2) {
    return `已完成 ${completedCount}/${totalCount} 个设施。继续建设基础设施，解锁更多高级建筑！`;
  }
  if (completedCount < totalCount) {
    return `已完成 ${completedCount}/${totalCount} 个设施。即将完成你的荒岛帝国，加油！`;
  }
  return '🎉 恭喜！所有设施都已建造完成，你建立了完善的荒岛基地！';
});

const nextUnlockable = computed(() => {
  for (const key of Object.keys(facilities)) {
    const f = facilities[key];
    if (f.unlocked && !f.completed && !f.building) {
      return { ...f, key, name: f.name, description: f.description, cost: f.cost, icon: f.icon };
    }
  }
  for (const key of Object.keys(facilities)) {
    const f = facilities[key];
    if (!f.completed) {
      return { ...f, key, name: f.name, description: f.description, cost: f.cost, icon: f.icon };
    }
  }
  return null;
});

const addMessage = (content) => {
  const now = new Date();
  const time = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;
  messageLog.value.push({ time, content });
  if (messageLog.value.length > 20) {
    messageLog.value.shift();
  }
};

const refreshFacilityUnlocks = () => {
  for (const key of Object.keys(facilities)) {
    const f = facilities[key];
    if (!f.unlocked && f.requires.length > 0) {
      const allRequirementsMet = f.requires.every(req => facilities[req]?.completed);
      if (allRequirementsMet) {
        f.unlocked = true;
        addMessage(`🔓 新设施解锁：${f.icon}【${f.name}】！${f.description}`);
        ElMessage.success(`解锁新设施：${f.name}`);
      }
    }
  }
};

const formatTime = (ms) => {
  const seconds = Math.floor(ms / 1000);
  if (seconds < 60) return `${seconds}秒`;
  const minutes = Math.floor(seconds / 60);
  if (minutes < 60) return `${minutes}分钟`;
  const hours = Math.floor(minutes / 60);
  const remainMin = minutes % 60;
  return remainMin > 0 ? `${hours}小时${remainMin}分钟` : `${hours}小时`;
};

const canAfford = (cost) => {
  for (const [resource, amount] of Object.entries(cost)) {
    if (resources.value[resource] < amount) return false;
  }
  return true;
};

const performGatherAction = (name, cost, gain, time, timeText) => {
  for (const [resource, amount] of Object.entries(cost)) {
    if (resources.value[resource] < amount) {
      ElMessage.error(`资源不足，无法${name}`);
      return false;
    }
  }
  for (const [resource, amount] of Object.entries(cost)) {
    resources.value[resource] -= amount;
  }
  addMessage(`开始${name}...`);
  setTimeout(() => {
    const finalGain = {};
    for (const [resource, amount] of Object.entries(gain)) {
      const bonus = productionBonuses.value[resource] || 1;
      const final = Math.round(amount * bonus);
      finalGain[resource] = final;
      resources.value[resource] += final;
    }
    addMessage(`${name}完成！获得了${Object.entries(finalGain).map(([k, v]) => `${v}${resourceNames[k]}`).join('、')}`);
    ElMessage.success(`${name}完成！`);
  }, time);
  return true;
};

const buildFacility = (facilityKey) => {
  const f = facilities[facilityKey];
  if (!f.unlocked || f.completed || f.building) return;
  if (!canAfford(f.cost)) {
    ElMessage.error(`资源不足，无法建造${f.name}`);
    return;
  }
  for (const [resource, amount] of Object.entries(f.cost)) {
    resources.value[resource] -= amount;
  }
  f.building = true;
  addMessage(`🏗️ 开始建造【${f.name}】...`);
  setTimeout(() => {
    f.completed = true;
    f.building = false;
    addMessage(`✅ ${f.icon}【${f.name}】建造完成！${f.description}`);
    ElMessage.success(`${f.name}建造完成！`);
    refreshFacilityUnlocks();
  }, f.buildTime);
  return true;
};

const availableActions = computed(() => {
  const actions = {};
  const baseGatherActions = {
    gatherFood: {
      key: 'gatherFood',
      icon: '🍓',
      title: '采集食物',
      desc: '在岛上寻找可食用的果实和动物',
      timeText: '30秒',
      cost: {},
      gain: { food: 20 },
      time: 30000,
      handler: gatherFood
    },
    collectWater: {
      key: 'collectWater',
      icon: '💧',
      title: '收集淡水',
      desc: '收集雨水或净化海水',
      timeText: '1分钟',
      cost: {},
      gain: { water: 30 },
      time: 60000,
      handler: collectWater
    },
    chopWood: {
      key: 'chopWood',
      icon: '🪓',
      title: '砍伐木材',
      desc: '砍伐树木获取木材资源',
      timeText: '2分钟',
      cost: {},
      gain: { wood: 15 },
      time: 120000,
      handler: chopWood
    },
    mineStone: {
      key: 'mineStone',
      icon: '⛏️',
      title: '挖掘石头',
      desc: '在岛上挖掘石头资源',
      timeText: '3分钟',
      cost: {},
      gain: { stone: 10 },
      time: 180000,
      handler: mineStone
    }
  };

  for (const [key, action] of Object.entries(baseGatherActions)) {
    const bonus = Object.entries(action.gain).map(([res, amt]) => {
      const rate = productionBonuses.value[res] || 1;
      if (rate !== 1) {
        return `${resourceNames[res]}+${Math.round(amt * rate)}`;
      }
      return '';
    }).filter(Boolean);
    actions[key] = {
      ...action,
      affordable: true,
      costText: '',
      bonusText: bonus.length > 0 ? `加成后: ${bonus.join(', ')}` : ''
    };
  }

  for (const [key, f] of Object.entries(facilities)) {
    if (f.unlocked && !f.completed && !f.building) {
      const costEntries = Object.entries(f.cost);
      const affordable = canAfford(f.cost);
      const costText = costEntries.map(([res, amt]) => {
        const hasEnough = resources.value[res] >= amt;
        return `${amt}${resourceNames[res]}${hasEnough ? '' : '(不足)'}`;
      }).join(', ');

      actions[`build_${key}`] = {
        key: `build_${key}`,
        icon: f.icon,
        title: `建造${f.name}`,
        desc: f.description,
        timeText: formatTime(f.buildTime),
        cost: f.cost,
        gain: {},
        time: f.buildTime,
        handler: () => buildFacility(key),
        affordable,
        costText,
        bonusText: ''
      };
    }
  }

  return actions;
});

const gatherFood = () => performGatherAction('采集食物', {}, { food: 20 }, 30000, '30秒');
const collectWater = () => performGatherAction('收集淡水', {}, { water: 30 }, 60000, '1分钟');
const chopWood = () => performGatherAction('砍伐木材', {}, { wood: 15 }, 120000, '2分钟');
const mineStone = () => performGatherAction('挖掘石头', {}, { stone: 10 }, 180000, '3分钟');

const exploreCell = (index) => {
  const cell = mapGrid.value[index];
  if (cell.explored) {
    ElMessage.info('这个区域已经探索过了');
    return;
  }
  ElMessageBox.confirm(
    `确定要探索这个区域吗？可能会遇到危险或发现资源。`,
    '探索未知区域',
    {
      confirmButtonText: '开始探索',
      cancelButtonText: '取消',
      type: 'warning'
    }
  ).then(() => {
    addMessage(`开始探索${cell.icon}区域...`);
    setTimeout(() => {
      cell.explored = true;
      const random = Math.random();
      if (random < 0.3) {
        const foodGain = Math.floor((Math.random() * 20 + 10) * productionBonuses.value.food);
        resources.value.food += foodGain;
        addMessage(`探索发现了食物！获得${foodGain}食物`);
        ElMessage.success(`探索发现了食物！获得${foodGain}食物`);
      } else if (random < 0.6) {
        const woodGain = Math.floor((Math.random() * 15 + 5) * productionBonuses.value.wood);
        resources.value.wood += woodGain;
        addMessage(`探索发现了木材！获得${woodGain}木材`);
        ElMessage.success(`探索发现了木材！获得${woodGain}木材`);
      } else if (random < 0.8) {
        const stoneGain = Math.floor((Math.random() * 10 + 5) * productionBonuses.value.stone);
        resources.value.stone += stoneGain;
        addMessage(`探索发现了石头！获得${stoneGain}石头`);
        ElMessage.success(`探索发现了石头！获得${stoneGain}石头`);
      } else {
        resources.value.food -= 10;
        resources.value.water -= 10;
        addMessage(`探索遇到了危险！损失了10食物和10水`);
        ElMessage.warning(`探索遇到了危险！损失了10食物和10水`);
      }
    }, 5000);
  }).catch(() => {
    addMessage('取消了探索');
  });
};

onMounted(() => {
  addMessage('欢迎来到海岛生存游戏！');
  setInterval(() => {
    const baseFood = 5 + (consumptionModifiers.value.food < 0 ? consumptionModifiers.value.food : 0);
    const baseWater = 5 + (consumptionModifiers.value.water < 0 ? consumptionModifiers.value.water : 0);
    resources.value.food -= baseFood;
    resources.value.water -= baseWater;

    for (const [res, val] of Object.entries(consumptionModifiers.value)) {
      if (val > 0) {
        resources.value[res] += val;
      }
    }

    if (resources.value.food <= 0 || resources.value.water <= 0) {
      ElMessageBox.alert(
        '你的食物或水耗尽了，游戏结束！',
        '游戏结束',
        {
          confirmButtonText: '重新开始',
          type: 'error'
        }
      ).then(() => {
        resources.value.food = 100;
        resources.value.water = 100;
        resources.value.wood = 100;
        resources.value.stone = 100;
        for (const key of Object.keys(facilities)) {
          facilities[key].completed = false;
          facilities[key].building = false;
          facilities[key].unlocked = facilities[key].requires.length === 0;
        }
        addMessage('重新开始游戏！');
      });
    }
  }, 60000);
});
</script>

<style scoped>
.island-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.island-header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.island-header h1 {
  font-size: 48px;
  margin: 0 0 10px 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.island-header p {
  font-size: 18px;
  margin: 0;
  opacity: 0.9;
}

.island-main {
  max-width: 1200px;
  margin: 0 auto;
}

.hint-panel {
  background: linear-gradient(135deg, #fff9e6 0%, #fff3cc 100%);
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  border: 2px solid #ffd666;
  display: flex;
  gap: 20px;
  align-items: flex-start;
}

.hint-icon {
  font-size: 40px;
  flex-shrink: 0;
}

.hint-content {
  flex: 1;
}

.hint-title {
  font-size: 16px;
  font-weight: bold;
  color: #d48806;
  margin-bottom: 6px;
}

.hint-text {
  font-size: 14px;
  color: #876800;
  line-height: 1.6;
}

.hint-next {
  flex: 0 0 280px;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 8px;
  padding: 16px;
}

.hint-next-label {
  font-size: 13px;
  font-weight: bold;
  color: #d48806;
  margin-bottom: 8px;
}

.hint-next-name {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  margin-bottom: 6px;
}

.hint-next-desc {
  font-size: 13px;
  color: #666;
  margin-bottom: 8px;
  line-height: 1.5;
}

.hint-next-cost {
  font-size: 12px;
  color: #d48806;
  font-weight: 500;
}

.stats-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.stat-icon {
  font-size: 48px;
  margin-right: 20px;
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 32px;
  font-weight: bold;
  color: #333;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 14px;
  color: #666;
}

.stat-modifier {
  font-size: 12px;
  margin-top: 4px;
  padding: 2px 8px;
  border-radius: 4px;
  display: inline-block;
}

.stat-modifier:not([class*="negative"]) {
  color: #67c23a;
  background: #f0f9eb;
}

.stat-bonus {
  font-size: 12px;
  color: #e6a23c;
  margin-top: 4px;
  padding: 2px 8px;
  background: #fdf6ec;
  border-radius: 4px;
  display: inline-block;
}

.facilities-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.facilities-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.facility-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 16px;
}

.facility-card {
  display: flex;
  gap: 16px;
  padding: 16px;
  border-radius: 10px;
  border: 2px solid #e4e7ed;
  background: #fafafa;
  transition: all 0.3s ease;
}

.facility-card.unlocked {
  background: #ecf5ff;
  border-color: #409eff;
}

.facility-card.completed {
  background: #f0f9eb;
  border-color: #67c23a;
}

.facility-card.locked {
  opacity: 0.7;
  background: #f5f5f5;
}

.facility-icon {
  font-size: 40px;
  flex-shrink: 0;
}

.facility-info {
  flex: 1;
  min-width: 0;
}

.facility-name {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  margin-bottom: 4px;
}

.facility-desc {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
  margin-bottom: 8px;
}

.facility-status {
  margin-bottom: 4px;
}

.status-completed {
  font-size: 13px;
  color: #67c23a;
  font-weight: 600;
}

.status-locked {
  font-size: 13px;
  color: #909399;
  font-weight: 500;
}

.status-available {
  font-size: 13px;
  color: #409eff;
  font-weight: 600;
}

.facility-requires {
  font-size: 12px;
  color: #e6a23c;
  background: #fdf6ec;
  padding: 4px 8px;
  border-radius: 4px;
}

.actions-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.actions-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.action-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.action-card {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.action-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  border-color: #667eea;
}

.action-card.disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.action-card.disabled:hover {
  transform: none;
  border-color: transparent;
  box-shadow: none;
}

.action-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.action-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
}

.action-desc {
  font-size: 14px;
  color: #666;
  margin-bottom: 8px;
  line-height: 1.5;
}

.action-time,
.action-cost {
  font-size: 12px;
  color: #999;
  margin-top: 4px;
}

.action-bonus {
  font-size: 12px;
  color: #67c23a;
  margin-top: 6px;
  padding: 4px 8px;
  background: #f0f9eb;
  border-radius: 4px;
  display: inline-block;
}

.map-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.map-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.map-container {
  text-align: center;
}

.map-grid {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 10px;
  justify-content: center;
  margin-bottom: 30px;
}

.map-cell {
  width: 100px;
  height: 100px;
  background: #f0f0f0;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid #ddd;
}

.map-cell:hover {
  transform: scale(1.05);
  border-color: #667eea;
}

.map-cell.explored {
  background: #e8f4fa;
  border-color: #409eff;
}

.map-legend {
  display: flex;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
}

.legend-icon {
  font-size: 24px;
}

.message-log {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.message-log h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.log-list {
  max-height: 300px;
  overflow-y: auto;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 10px;
}

.log-item {
  display: flex;
  margin-bottom: 8px;
  padding: 8px;
  background: #f8f9fa;
  border-radius: 4px;
}

.log-time {
  font-weight: bold;
  color: #409eff;
  margin-right: 12px;
  min-width: 60px;
}

.log-content {
  flex: 1;
  color: #666;
}

@media (max-width: 768px) {
  .island-header h1 {
    font-size: 32px;
  }

  .hint-panel {
    flex-direction: column;
  }

  .hint-next {
    flex: 1;
    width: 100%;
  }

  .stats-panel {
    grid-template-columns: repeat(2, 1fr);
  }

  .action-grid {
    grid-template-columns: 1fr;
  }

  .facility-grid {
    grid-template-columns: 1fr;
  }
}
</style>