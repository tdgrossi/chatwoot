<script setup>
import { ref, computed, onMounted } from 'vue';
import { usePipelineStore } from '../../../../stores/pipeline';
import { useStore } from 'dashboard/composables/store';
import { useAlert } from 'dashboard/composables';
import { useAdmin } from 'dashboard/composables/useAdmin';
import { OnClickOutside } from '@vueuse/components';
import KanbanBoard from 'dashboard/components/kanban/KanbanBoard.vue';
import StageManagementModal from 'dashboard/components/pipeline/StageManagementModal.vue';
import Button from 'dashboard/components-next/button/Button.vue';
import DropdownMenu from 'dashboard/components-next/dropdown-menu/DropdownMenu.vue';
import Checkbox from 'dashboard/components-next/checkbox/Checkbox.vue';
import PipelineStatsPanel from 'dashboard/components/pipeline/PipelineStatsPanel.vue';
import ContactSidebar from 'dashboard/components/pipeline/ContactSidebar.vue';

const pipelineStore = usePipelineStore();
const store = useStore();
const { isAdmin } = useAdmin();

const showManageStages = ref(false);
const isStageFilterOpen = ref(false);
const isMoveStageOpen = ref(false);

// Bulk selection state
// eslint-disable-next-line no-use-before-define
const selectedContactIds = ref([]);

const showBulkActionBar = computed(() => selectedContactIds.value.length > 0);
const selectedCount = computed(() => selectedContactIds.value.length);
// eslint-disable-next-line no-use-before-define
const isAllSelected = computed(() => {
  if (sortedContacts.value.length === 0) return false;
  return sortedContacts.value.every(c =>
    selectedContactIds.value.includes(c.id)
  );
});

const toggleContactSelection = contactId => {
  const index = selectedContactIds.value.indexOf(contactId);
  if (index === -1) {
    selectedContactIds.value.push(contactId);
  } else {
    selectedContactIds.value.splice(index, 1);
  }
};

const toggleAllSelection = () => {
  if (isAllSelected.value) {
    selectedContactIds.value = [];
  } else {
    selectedContactIds.value = sortedContacts.value.map(c => c.id);
  }
};

const clearSelection = () => {
  selectedContactIds.value = [];
};

// eslint-disable-next-line no-use-before-define
const bulkMoveToStage = async stageId => {
  const contactsToMove = selectedContactIds.value;
  isMoveStageOpen.value = false;
  try {
    const toKey = stageId == null ? null : Number(stageId);
    await Promise.all(
      contactsToMove.map(async contactId => {
        const contact = contactsMap.value[contactId];
        if (!contact) return;
        const fromStageId = contact.pipeline_stage_id;
        const fromKey = fromStageId == null ? null : Number(fromStageId);
        if (fromKey === toKey) return;
        await pipelineStore.moveContactToStage({
          contactId,
          fromStageId: String(fromKey ?? 'unassigned'),
          toStageId: String(toKey ?? 'unassigned'),
        });
        syncContactsAfterStageChange(contactId, fromKey, toKey);
      })
    );
    useAlert(`${contactsToMove.length} contacts moved successfully.`);
    clearSelection();
  } catch (error) {
    useAlert('Failed to move contacts. Please try again.');
  }
};

// eslint-disable-next-line no-use-before-define
const bulkDelete = async () => {
  if (
    !confirm(
      `Delete ${selectedContactIds.value.length} contacts? This cannot be undone.`
    )
  )
    return;
  try {
    await Promise.all(
      selectedContactIds.value.map(async contactId => {
        await store.dispatch('contacts/delete', contactId);
        delete contactsMap.value[contactId];
      })
    );
    useAlert(`${selectedContactIds.value.length} contacts deleted.`);
    clearSelection();
    await loadAllContacts();
  } catch (error) {
    useAlert('Failed to delete contacts. Please try again.');
  }
};

const handleBulkStageChange = ({ action, value }) => {
  if (action === 'bulk-stage') {
    bulkMoveToStage(value);
    isMoveStageOpen.value = false;
  }
};

// Loading state
const isLoading = ref(true);

// All contacts keyed by id (for quick lookup)
const contactsMap = ref({});

// Contacts grouped by stage id (null = unassigned)
const contactsByStage = ref({});

// Sidebar state
const selectedContact = ref(null);
const isSidebarOpen = ref(false);

// Computed: ordered stages by position
const orderedStages = computed(() =>
  [...(pipelineStore.stages || [])].sort((a, b) => a.position - b.position)
);

// Computed: unassigned contacts (pipeline_stage_id = null)
const unassignedContacts = computed(() =>
  Object.values(contactsMap.value).filter(c => !c.pipeline_stage_id)
);

// Computed: contacts per stage (from contactsByStage)
// DEDUPLICATION: ensure no contact appears in multiple stages due to reactivity edge cases.
// When a contact appears in multiple stages, keep the one in the stage that matches
// its pipeline_stage_id (canonical data from contactsMap). Remove from all other stages.
const stageContacts = computed(() => {
  const result = {};
  // Track which contacts appear in which stages (by contactsByStage keys)
  const contactToStages = {};
  Object.entries(contactsByStage.value).forEach(([stageId, contacts]) => {
    (contacts || []).forEach(c => {
      if (!contactToStages[c.id]) contactToStages[c.id] = [];
      contactToStages[c.id].push(Number(stageId));
    });
  });

  // For each stage, include only contacts whose pipeline_stage_id matches the stage id
  orderedStages.value.forEach(stage => {
    const raw = contactsByStage.value[stage.id] || [];
    const deduped = raw.filter(c => {
      const actualStage = contactsMap.value[c.id]?.pipeline_stage_id;
      // Keep contact only if its canonical pipeline_stage_id matches this stage
      if (actualStage !== stage.id) {
        const inStages = contactToStages[c.id] || [];
        console.log(
          `[stageContacts] DEDUP: contact ${c.id} pipeline_stage_id=${actualStage} != stage ${stage.id}, inStages=${JSON.stringify(inStages)}, removing`
        );
        return false;
      }
      return true;
    });
    result[stage.id] = deduped;
  });
  return result;
});

// Computed: unassigned count
const unassignedCount = computed(() => unassignedContacts.value.length);

// Load all stages
const loadStages = async () => {
  try {
    await pipelineStore.fetchStages();
  } catch (error) {
    useAlert('Failed to load pipeline stages.');
  }
};

// Load contacts for a single stage via Vuex action
const loadContactsForStage = async stageId => {
  try {
    await store.dispatch('contacts/fetchByStage', {
      stageId,
      sortAttr: 'name',
    });
  } catch (error) {
    // Non-blocking: stage may have no contacts
  }
};

// Load all contacts (stages + unassigned) and group by stage
const loadAllContacts = async () => {
  console.log('[leads] loadAllContacts called');
  // Get contacts from Vuex store (fetched by stages)
  const allContacts = Object.values(store.state.contacts?.records || {});
  console.log(
    '[leads] loadAllContacts allContacts:',
    allContacts.map(c => ({ id: c.id, stage: c.pipeline_stage_id }))
  );

  // Group contacts by pipeline_stage_id
  const grouped = {};
  allContacts.forEach(contact => {
    const stageId = contact.pipeline_stage_id;
    if (!stageId) {
      // Unassigned - tracked separately
      contactsMap.value[contact.id] = contact;
    } else {
      if (!grouped[stageId]) {
        grouped[stageId] = [];
      }
      grouped[stageId].push(contact);
      contactsMap.value[contact.id] = contact;
    }
  });

  contactsByStage.value = grouped;
};

// Fetch contacts for each stage (parallel)
const fetchContactsForAllStages = async () => {
  const stages = pipelineStore.stages || [];
  await Promise.all(
    stages.map(stage =>
      store.dispatch('contacts/fetchByStage', { stageId: stage.id })
    )
  );
  await loadAllContacts();
};

// Fetch unassigned contacts (stageId = null)
const fetchUnassignedContacts = async () => {
  try {
    await store.dispatch('contacts/fetchByStage', { stageId: null });
    // After fetching, loadAllContacts will pick up unassigned via pipeline_stage_id = null
    const allContacts = Object.values(store.state.contacts?.records || {});
    allContacts.forEach(contact => {
      if (!contact.pipeline_stage_id) {
        contactsMap.value[contact.id] = contact;
      }
    });
  } catch (error) {
    // Non-blocking
  }
};

// Sync LeadsIndex local state after stage change.
// pipelineStore.moveContactToStage() updates Vuex store but LeadsIndex has its own
// contactsMap and contactsByStage refs. This function syncs local refs back from Vuex.
//
// IMPORTANT: For drag-drop (handleDrop), contactsByStage is ALREADY updated optimistically
// by handleDrop BEFORE the API call. Calling syncContactsAfterStageChange AFTER the API call
// must NOT re-modify contactsByStage, because Vuex still has the OLD pipeline_stage_id at that
// point (EDIT_CONTACT commits the new value after the API response arrives, but sync runs BEFORE
// that commit completes). Re-modifying contactsByStage based on stale Vuex data would re-add
// the contact to the OLD stage.
//
// For sidebar changes (handleSidebarStageChange), contactsByStage is NOT updated optimistically,
// so this function MUST update contactsByStage.
//
// The `skipContactsByStageSync` parameter controls this: true = skip contactsByStage (drag-drop),
// false = update contactsByStage (sidebar).
const syncContactsAfterStageChange = (
  contactId,
  fromStageId,
  toStageId,
  skipContactsByStageSync = false
) => {
  console.log('[leads] syncContactsAfterStageChange called', {
    contactId,
    fromStageId,
    toStageId,
    skipContactsByStageSync,
  });
  console.log(
    '[leads] store.state.contacts.records keys:',
    Object.keys(store.state.contacts?.records || {})
  );
  const updatedContact = store.state.contacts?.records?.[contactId];
  console.log(
    '[leads] updatedContact from store:',
    updatedContact ? updatedContact.id : 'UNDEFINED!'
  );
  if (!updatedContact) return;

  // Always update contactsMap with the fresh contact data from Vuex (this is always correct)
  contactsMap.value[contactId] = updatedContact;

  // Skip contactsByStage modification for drag-drop (already handled by handleDrop's optimistic update)
  // Only modify contactsByStage for sidebar changes where no optimistic update occurred.
  if (skipContactsByStageSync) {
    console.log(
      '[leads] syncContactsAfterStageChange: skipping contactsByStage sync (drag-drop flow, already optimistic)'
    );
    return;
  }

  // Sync contactsByStage: remove from source, add to destination (sidebar flow only)
  const fromKey =
    fromStageId === null || fromStageId === 'unassigned'
      ? null
      : Number(fromStageId);
  const toKey =
    toStageId === null || toStageId === 'unassigned' ? null : Number(toStageId);
  console.log('[leads] syncContactsAfterStageChange contactsByStage update', {
    fromKey,
    toKey,
  });

  // Remove from source stage
  if (fromKey !== null && contactsByStage.value[fromKey]) {
    contactsByStage.value[fromKey] = contactsByStage.value[fromKey].filter(
      c => String(c.id) !== String(contactId)
    );
  } else if (fromKey === null && contactsByStage.value.null) {
    contactsByStage.value.null = contactsByStage.value.null.filter(
      c => String(c.id) !== String(contactId)
    );
  }

  // Add to destination stage
  if (toKey !== null) {
    console.log(
      '[leads] before add - contactsByStage[' + toKey + ']:',
      contactsByStage.value[toKey]?.map(c => c.id)
    );
    if (!contactsByStage.value[toKey]) {
      contactsByStage.value[toKey] = [];
    }
    contactsByStage.value[toKey] = contactsByStage.value[toKey].filter(
      c => String(c.id) !== String(contactId)
    );
    contactsByStage.value[toKey].push(updatedContact);
    console.log(
      '[leads] after add - contactsByStage[' + toKey + ']:',
      contactsByStage.value[toKey]?.map(c => c.id)
    );
  } else if (toKey === null) {
    console.log(
      '[leads] before add - contactsByStage[null]:',
      contactsByStage.value.null?.map(c => c.id)
    );
    if (!contactsByStage.value.null) {
      contactsByStage.value.null = [];
    }
    contactsByStage.value.null = contactsByStage.value.null.filter(
      c => String(c.id) !== String(contactId)
    );
    contactsByStage.value.null.push(updatedContact);
    console.log(
      '[leads] after add - contactsByStage[null]:',
      contactsByStage.value.null?.map(c => c.id)
    );
  }

  console.log(
    '[leads] contactsByStage keys:',
    Object.keys(contactsByStage.value)
  );
  // Force Vue reactivity on contactsByStage
  contactsByStage.value = { ...contactsByStage.value };
};

// Called when user selects a new stage from the sidebar dropdown.
// Performs optimistic local update then calls pipelineStore.moveContactToStage().
// On success: syncs local state back from store (via syncContactsAfterStageChange).
// On failure: store action reverts + shows toast; we reload to ensure consistency.
const handleSidebarStageChange = async ({ toStageId }) => {
  const contact = selectedContact.value;
  if (!contact) return;

  const fromStageId = contact.pipeline_stage_id;

  // Normalize: null/undefined -> null, stage ids -> Number
  const normalizedFrom = fromStageId == null ? null : Number(fromStageId);
  const normalizedTo = toStageId == null ? null : Number(toStageId);

  // Skip if no actual change
  if (normalizedFrom === normalizedTo) return;

  // Optimistic local update (matches store behavior)
  contactsMap.value[contact.id] = {
    ...contact,
    pipeline_stage_id: normalizedTo,
  };

  try {
    await pipelineStore.moveContactToStage({
      contactId: contact.id,
      fromStageId: String(normalizedFrom ?? 'unassigned'),
      toStageId: String(normalizedTo ?? 'unassigned'),
    });
    // Sync store state back to LeadsIndex local refs
    syncContactsAfterStageChange(contact.id, normalizedFrom, normalizedTo);
  } catch (error) {
    console.log(
      '[leads] handleSidebarStageChange catch block firing, error:',
      error?.message || error,
      '| contactId:',
      contact.id
    );
    console.log('[leads] RELOADING contacts (this causes revert!)');
    // Store action handles revert + toast. Reload to ensure consistency.
    await fetchContactsForAllStages();
    await fetchUnassignedContacts();
  }
};

// Initialize: load stages, then load all contacts grouped by stage
onMounted(async () => {
  isLoading.value = true;
  try {
    await loadStages();
    // Fetch contacts for all stages in parallel
    await fetchContactsForAllStages();
    // Also fetch unassigned
    await fetchUnassignedContacts();
  } catch (error) {
    useAlert('Failed to load contacts. Please refresh.');
  } finally {
    isLoading.value = false;
  }
});

// Handle drag-drop
const handleDrop = async event => {
  const { contactId, fromStageId, toStageId } = event;
  console.log('[handleDrop] ========== START ==========');
  console.log('[handleDrop] Input:', { contactId, fromStageId, toStageId });
  if (!contactId) return;
  if (fromStageId === toStageId) return; // No-op if dropped in same column

  // Perform optimistic move locally
  const contact = contactsMap.value[contactId];
  if (!contact) return;

  // Normalize keys: 'unassigned' -> null, numeric stage ids as strings and numbers
  const fromKey = fromStageId === 'unassigned' ? null : String(fromStageId);
  const toKey = toStageId === 'unassigned' ? null : String(toStageId);

  // Numeric versions for contactsByStage object keys (must match API types)
  const fromNumKey =
    fromKey === 'null' ? null : fromKey === null ? null : Number(fromKey);
  const toNumKey = (() => {
    if (toKey === 'null') return null;
    if (toKey === null) return null;
    return Number(toKey);
  })();

  console.log('[handleDrop] Keys normalized:', {
    fromKey,
    toKey,
    fromNumKey,
    toNumKey,
  });
  console.log(
    '[handleDrop] contactsByStage BEFORE optimistic update:',
    JSON.parse(JSON.stringify(contactsByStage.value))
  );
  console.log(
    '[handleDrop] contactsMap[contactId] BEFORE:',
    contactsMap.value[contactId]?.pipeline_stage_id
  );

  // Optimistically update contactsMap
  // Use toNumKey (NUMBER) to match the type that loadAllContacts uses for grouping.
  // API returns NUMBER, loadAllContacts groups by NUMBER pipeline_stage_id.
  // Using toKey (STRING) would cause a type mismatch: contactsByStage['3'] vs contactsByStage[3].
  contactsMap.value[contactId] = {
    ...contact,
    pipeline_stage_id: toNumKey,
  };
  console.log(
    '[handleDrop] contactsMap[contactId] AFTER:',
    contactsMap.value[contactId]?.pipeline_stage_id
  );

  // Remove from source stage (handles both numeric stage and unassigned/null)
  // Normalize contactId for comparison (both may be strings or numbers)
  const contactIdNum = Number(contactId);
  const fromKeyForRemove = fromNumKey !== null ? fromNumKey : null;
  const toKeyForRemove = toNumKey !== null ? toNumKey : null;

  if (fromKeyForRemove !== null) {
    const sourceArr = contactsByStage.value[fromKeyForRemove] || [];
    const filteredSource = sourceArr.filter(c => Number(c.id) !== contactIdNum);
    contactsByStage.value[fromKeyForRemove] = filteredSource;
    console.log(
      `[handleDrop] Removed from stage ${fromKeyForRemove}: before=${sourceArr.map(c => c.id)}, after=${filteredSource.map(c => c.id)}`
    );
  } else if (fromKeyForRemove === null && contactsByStage.value.null) {
    // Contact was in unassigned column
    const sourceArr = contactsByStage.value.null || [];
    const filteredSource = sourceArr.filter(c => Number(c.id) !== contactIdNum);
    contactsByStage.value.null = filteredSource;
    console.log(
      `[handleDrop] Removed from unassigned: before=${sourceArr.map(c => c.id)}, after=${filteredSource.map(c => c.id)}`
    );
  }

  // Initialize and clear destination stage (remove contact if already there)
  if (toKeyForRemove !== null) {
    if (!contactsByStage.value[toKeyForRemove]) {
      contactsByStage.value[toKeyForRemove] = [];
    }
    const targetArr = contactsByStage.value[toKeyForRemove] || [];
    const filteredTarget = targetArr.filter(c => Number(c.id) !== contactIdNum);
    contactsByStage.value[toKeyForRemove] = filteredTarget;
    console.log(
      `[handleDrop] Cleared from target stage ${toKeyForRemove}: before=${targetArr.map(c => c.id)}, after=${filteredTarget.map(c => c.id)}`
    );
  } else if (toKeyForRemove === null) {
    if (!contactsByStage.value.null) {
      contactsByStage.value.null = [];
    }
    const targetArr = contactsByStage.value.null || [];
    const filteredTarget = targetArr.filter(c => Number(c.id) !== contactIdNum);
    contactsByStage.value.null = filteredTarget;
  }
  // Force reactivity
  contactsByStage.value = { ...contactsByStage.value };
  console.log(
    '[handleDrop] contactsByStage AFTER remove:',
    JSON.parse(JSON.stringify(contactsByStage.value))
  );

  // Add contact to new stage
  const movedContact = contactsMap.value[contactId];
  if (toNumKey !== null) {
    contactsByStage.value[toNumKey].push(movedContact);
  } else if (toNumKey === null) {
    if (!contactsByStage.value.null) contactsByStage.value.null = [];
    contactsByStage.value.null.push(movedContact);
  }
  // Force reactivity again so new stage shows the contact
  contactsByStage.value = { ...contactsByStage.value };
  console.log(
    '[handleDrop] contactsByStage AFTER add:',
    JSON.parse(JSON.stringify(contactsByStage.value))
  );

  // Call store action for API call with revert on failure
  console.log('[handleDrop] calling moveContactToStage', {
    contactId,
    fromKey,
    toKey,
  });
  try {
    await pipelineStore.moveContactToStage({
      contactId,
      fromStageId: fromKey,
      toStageId: toKey,
    });
    console.log('[handleDrop] moveContactToStage SUCCESS');
    console.log(
      '[handleDrop] Vuex records[contactId] AFTER API:',
      store.state.contacts?.records?.[contactId]?.pipeline_stage_id
    );
    // Sync store state back to LeadsIndex local refs.
    // skipContactsByStageSync=true: contactsByStage was already updated optimistically
    // by handleDrop above. Vuex still has old pipeline_stage_id, so we must NOT
    // re-modify contactsByStage (would re-add to wrong stage).
    console.log(
      '[handleDrop] calling syncContactsAfterStageChange with skip=true'
    );
    syncContactsAfterStageChange(contactId, fromNumKey, toNumKey, true);
    console.log(
      '[handleDrop] contactsByStage AFTER sync:',
      JSON.parse(JSON.stringify(contactsByStage.value))
    );
    console.log('[handleDrop] ========== END (SUCCESS) ==========');
  } catch (error) {
    console.log(
      '[handleDrop] catch block firing, error:',
      error?.message || error,
      '| contactId:',
      contactId
    );
    console.log('[leads] RELOADING contacts (this causes revert!)');
    // Store action handles revert + toast; reload contacts to ensure consistency
    await fetchContactsForAllStages();
    await fetchUnassignedContacts();
    console.log('[handleDrop] ========== END (ERROR) ==========');
  }
};

// Open contact sidebar on card click
const handleCardClick = contact => {
  selectedContact.value = contact;
  isSidebarOpen.value = true;
};

// View toggle state (default to kanban per D-05)
const currentView = localStorage.getItem('crm_pipeline_view') || 'kanban';
const activeView = ref(currentView);

// Stage filter state (default to 'all')
const activeFilter = ref('all');

// Sort state (default: name asc per D-07)
const sortKey = ref('name');
const sortOrder = ref('asc');

const setView = view => {
  localStorage.setItem('crm_pipeline_view', view);
  activeView.value = view;
};

const stageFilterOptions = computed(() => {
  const options = [
    {
      action: 'filter',
      value: 'all',
      label: 'All stages',
      isSelected: activeFilter.value === 'all',
    },
    {
      action: 'filter',
      value: 'unassigned',
      label: 'Unassigned',
      isSelected: activeFilter.value === 'unassigned',
    },
  ];
  orderedStages.value.forEach(stage => {
    options.push({
      action: 'filter',
      value: stage.id,
      label: stage.name,
      isSelected: activeFilter.value === stage.id,
    });
  });
  return options;
});

const activeFilterLabel = computed(() => {
  if (activeFilter.value === 'all') return 'All stages';
  if (activeFilter.value === 'unassigned') return 'Unassigned';
  const stage = orderedStages.value.find(s => s.id === activeFilter.value);
  return stage ? stage.name : 'All stages';
});

const bulkStageOptions = computed(() => {
  const options = [{ action: 'bulk-stage', value: null, label: 'Unassigned' }];
  orderedStages.value.forEach(stage => {
    options.push({ action: 'bulk-stage', value: stage.id, label: stage.name });
  });
  return options;
});

const handleFilterChange = ({ action, value }) => {
  if (action === 'filter') {
    activeFilter.value = value;
    isStageFilterOpen.value = false;
  }
};

// Handle filter-change event from PipelineStatsPanel
const handleStatsFilterChange = stageId => {
  activeFilter.value = stageId;
};

const filteredContacts = computed(() => {
  const all = Object.values(contactsMap.value);
  if (activeFilter.value === 'all') return all;
  if (activeFilter.value === 'unassigned') {
    return all.filter(c => !c.pipeline_stage_id);
  }
  return all.filter(
    c => String(c.pipeline_stage_id) === String(activeFilter.value)
  );
});

const sortedContacts = computed(() => {
  const contacts = [...filteredContacts.value];
  if (!sortKey.value) return contacts;
  return contacts.sort((a, b) => {
    const aVal = a[sortKey.value] || '';
    const bVal = b[sortKey.value] || '';
    const cmp = String(aVal).localeCompare(String(bVal));
    return sortOrder.value === 'asc' ? cmp : -cmp;
  });
});

const toggleSort = key => {
  if (sortKey.value === key) {
    if (sortOrder.value === 'asc') sortOrder.value = 'desc';
    else if (sortOrder.value === 'desc') {
      sortKey.value = null;
      sortOrder.value = null;
    }
  } else {
    sortKey.value = key;
    sortOrder.value = 'asc';
  }
};

// Open contact sidebar on row click
const handleRowClick = contact => {
  selectedContact.value = contact;
  isSidebarOpen.value = true;
};

const getStageName = stageId => {
  if (!stageId) return null;
  const stagesById = pipelineStore.getStagesById;
  return stagesById[stageId]?.name || null;
};

const getStageColor = stageId => {
  if (!stageId) return null;
  const stagesById = pipelineStore.getStagesById;
  return stagesById[stageId]?.color || null;
};

const formatDate = dateStr => {
  if (!dateStr) return '—';
  const date = new Date(dateStr);
  const now = new Date();
  const diffDays = Math.floor((now - date) / (1000 * 60 * 60 * 24));
  if (diffDays < 7) {
    if (diffDays === 0) return 'Today';
    if (diffDays === 1) return 'Yesterday';
    return `${diffDays}d ago`;
  }
  return date.toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
  });
};
</script>

<template>
  <div class="leads-index w-full">
    <!-- Header with page title, filter, view toggle, and manage stages -->
    <div
      class="flex items-center justify-between px-4 py-3 border-b border-n-weak"
    >
      <h1 class="text-base font-semibold text-n-slate-12">Pipeline</h1>
      <div class="flex items-center gap-2">
        <!-- Stage Filter Dropdown -->
        <div class="relative">
          <OnClickOutside @trigger="isStageFilterOpen = false">
            <Button
              variant="outline"
              color="slate"
              size="sm"
              icon="i-lucide-filter"
              :label="activeFilterLabel"
              @click="isStageFilterOpen = !isStageFilterOpen"
            />
            <DropdownMenu
              v-if="isStageFilterOpen"
              :menu-items="stageFilterOptions"
              class="absolute left-0 top-full mt-2 z-50"
              @action="handleFilterChange"
            />
          </OnClickOutside>
        </div>

        <!-- View Toggle Button Group -->
        <div
          class="hidden sm:flex gap-0 rounded-lg border border-n-weak overflow-hidden"
        >
          <!-- Kanban toggle -->
          <Button
            ghost
            color="slate"
            size="sm"
            icon="i-lucide-columns"
            :class="{ '!bg-n-brand !text-white': activeView === 'kanban' }"
            class="!rounded-none"
            aria-label="Kanban view"
            :aria-pressed="activeView === 'kanban'"
            @click="setView('kanban')"
          />
          <!-- List toggle -->
          <Button
            ghost
            color="slate"
            size="sm"
            icon="i-lucide-list"
            :class="{ '!bg-n-brand !text-white': activeView === 'list' }"
            class="!rounded-none"
            aria-label="List view"
            :aria-pressed="activeView === 'list'"
            @click="setView('list')"
          />
        </div>

        <!-- Manage Stages button (admin only) -->
        <Button
          v-if="isAdmin"
          label="Manage Stages"
          icon="i-lucide-settings"
          variant="outline"
          color="slate"
          size="sm"
          class="hidden md:inline-flex"
          @click="showManageStages = true"
        />
      </div>
    </div>

    <!-- Pipeline Stats Panel -->
    <PipelineStatsPanel @filter-change="handleStatsFilterChange" />

    <!-- Kanban board or List view based on activeView -->
    <template v-if="activeView === 'kanban'">
      <template v-if="isLoading">
        <div class="p-4">
          <div class="kanban-board flex gap-4">
            <!-- Skeleton for unassigned column -->
            <div class="flex-shrink-0 w-70">
              <div
                class="flex items-center justify-between px-3 py-2.5 mb-2 rounded-t-lg bg-n-alpha-1"
              >
                <div class="h-4 w-24 bg-n-slate-3 rounded animate-pulse" />
                <div class="h-5 w-5 bg-n-slate-3 rounded-full animate-pulse" />
              </div>
              <div class="flex flex-col gap-2 p-1">
                <div
                  v-for="i in 3"
                  :key="i"
                  class="h-14 bg-n-slate-3 rounded-lg animate-pulse"
                />
              </div>
            </div>
            <!-- Skeleton for stage columns -->
            <div v-for="i in 2" :key="i" class="flex-shrink-0 w-70">
              <div
                class="flex items-center justify-between px-3 py-2.5 mb-2 rounded-t-lg bg-n-alpha-1"
              >
                <div class="h-4 w-32 bg-n-slate-3 rounded animate-pulse" />
                <div class="h-5 w-5 bg-n-slate-3 rounded-full animate-pulse" />
              </div>
              <div class="flex flex-col gap-2 p-1">
                <div
                  v-for="j in 2"
                  :key="j"
                  class="h-14 bg-n-slate-3 rounded-lg animate-pulse"
                />
              </div>
            </div>
          </div>
        </div>
      </template>
      <KanbanBoard
        v-else
        :stages="orderedStages"
        :contacts-by-stage="stageContacts"
        :unassigned-contacts="unassignedContacts"
        :unassigned-count="unassignedCount"
        :is-loading="isLoading"
        :selected-contact-ids="selectedContactIds"
        @drop="handleDrop"
        @cardclick="handleCardClick"
        @cardselect="toggleContactSelection"
      />
    </template>

    <!-- List view -->
    <template v-else-if="activeView === 'list'">
      <div v-if="isLoading" class="p-4">
        <!-- Loading skeleton rows -->
        <table class="min-w-full table-auto">
          <thead class="border-t border-n-weak bg-n-alpha-1">
            <tr>
              <th class="py-4 ltr:pr-4 rtl:pl-4 text-start w-10" />
              <th
                v-for="(header, i) in [
                  'Name',
                  'Email',
                  'Company',
                  'Phone',
                  'Stage',
                  'Last Activity',
                  'Created',
                ]"
                :key="i"
                class="py-4 ltr:pr-4 rtl:pl-4 text-start text-xs font-semibold text-n-slate-12 uppercase tracking-wide"
              >
                Loading...
              </th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="i in 5" :key="i" class="border-b border-n-weak">
              <td class="py-3 px-4">
                <div class="h-4 w-32 bg-n-slate-3 rounded animate-pulse" />
              </td>
              <td class="py-3 px-4">
                <div class="h-4 w-40 bg-n-slate-3 rounded animate-pulse" />
              </td>
              <td class="py-3 px-4">
                <div class="h-4 w-24 bg-n-slate-3 rounded animate-pulse" />
              </td>
              <td class="py-3 px-4">
                <div class="h-4 w-20 bg-n-slate-3 rounded animate-pulse" />
              </td>
              <td class="py-3 px-4">
                <div class="h-4 w-24 bg-n-slate-3 rounded animate-pulse" />
              </td>
              <td class="py-3 px-4">
                <div class="h-4 w-20 bg-n-slate-3 rounded animate-pulse" />
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Actual list table -->
      <div v-else class="overflow-x-auto leads-list-table px-6">
        <table class="min-w-full table-auto divide-y divide-n-weak">
          <thead class="border-t border-n-weak bg-n-alpha-1 sticky top-0 z-10">
            <tr>
              <th class="py-3 ltr:pr-4 rtl:pl-4 text-start w-10">
                <Checkbox
                  :model-value="isAllSelected"
                  :indeterminate="selectedCount > 0 && !isAllSelected"
                  @change="toggleAllSelection"
                />
              </th>
              <!-- Name column (sortable) -->
              <th class="py-3 ltr:pr-4 rtl:pl-4 text-start">
                <button
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide flex items-center gap-1 hover:text-n-brand transition-colors"
                  @click="toggleSort('name')"
                >
                  Name
                  <span
                    v-if="sortKey === 'name'"
                    class="i-lucide-chevrons-up-down text-n-slate-9 size-3"
                  />
                  <span
                    v-else
                    class="i-lucide-chevrons-up text-n-slate-8 size-3 opacity-70"
                  />
                </button>
              </th>
              <!-- Email column (sortable) -->
              <th class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4 text-start w-48">
                <button
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide flex items-center gap-1 hover:text-n-brand transition-colors"
                  @click="toggleSort('email')"
                >
                  Email
                  <span
                    v-if="sortKey === 'email'"
                    class="i-lucide-chevrons-up-down text-n-slate-9 size-3"
                  />
                  <span
                    v-else
                    class="i-lucide-chevrons-up text-n-slate-8 size-3 opacity-70"
                  />
                </button>
              </th>
              <!-- Company column -->
              <th class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4 text-start">
                <span
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide"
                  >Company</span>
              </th>
              <!-- Phone column (not sortable) -->
              <th class="hidden lg:table-cell py-3 ltr:pr-4 rtl:pl-4 text-start">
                <span
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide"
                  >Phone</span>
              </th>
              <!-- Stage column (sortable) -->
              <th class="py-3 ltr:pr-4 rtl:pl-4 text-start">
                <button
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide flex items-center gap-1 hover:text-n-brand transition-colors"
                  @click="toggleSort('pipeline_stage_id')"
                >
                  Stage
                  <span
                    v-if="sortKey === 'pipeline_stage_id'"
                    class="i-lucide-chevrons-up-down text-n-slate-9 size-3"
                  />
                  <span
                    v-else
                    class="i-lucide-chevrons-up text-n-slate-8 size-3 opacity-70"
                  />
                </button>
              </th>
              <!-- Last Activity column (sortable) -->
              <th class="hidden lg:table-cell py-3 ltr:pr-4 rtl:pl-4 text-start">
                <button
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide flex items-center gap-1 hover:text-n-brand transition-colors"
                  @click="toggleSort('last_activity_at')"
                >
                  Last Activity
                  <span
                    v-if="sortKey === 'last_activity_at'"
                    class="i-lucide-chevrons-up-down text-n-slate-9 size-3"
                  />
                  <span
                    v-else
                    class="i-lucide-chevrons-up text-n-slate-8 size-3 opacity-70"
                  />
                </button>
              </th>
              <!-- Created column (sortable) -->
              <th class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4 text-start">
                <button
                  class="text-xs font-semibold text-n-slate-12 uppercase tracking-wide flex items-center gap-1 hover:text-n-brand transition-colors"
                  @click="toggleSort('created_at')"
                >
                  Created
                  <span
                    v-if="sortKey === 'created_at'"
                    class="i-lucide-chevrons-up-down text-n-slate-9 size-3"
                  />
                  <span
                    v-else
                    class="i-lucide-chevrons-up text-n-slate-8 size-3 opacity-70"
                  />
                </button>
              </th>
            </tr>
          </thead>
          <tbody class="divide-y divide-n-weak">
            <template v-if="Object.keys(contactsMap).length === 0">
              <tr>
                <td colspan="8" class="py-20 text-center">
                  <div class="flex flex-col items-center justify-center gap-3">
                    <span class="i-lucide-inbox size-12 text-n-slate-8" />
                    <h3 class="text-base font-semibold text-n-slate-12">
                      No contacts yet
                    </h3>
                    <p class="text-sm text-n-slate-11 max-w-xs text-center">
                      Add contacts to your pipeline to see them here.
                    </p>
                  </div>
                </td>
              </tr>
            </template>
            <template v-else-if="sortedContacts.length === 0">
              <tr>
                <td colspan="8" class="py-20 text-center">
                  <div class="flex flex-col items-center justify-center gap-3">
                    <span class="i-lucide-filter size-12 text-n-slate-8" />
                    <h3 class="text-base font-semibold text-n-slate-12">
                      No contacts match your filters
                    </h3>
                    <p class="text-sm text-n-slate-11 max-w-xs text-center">
                      Try selecting a different stage or clearing the filter.
                    </p>
                  </div>
                </td>
              </tr>
            </template>
            <template v-else>
              <tr
                v-for="contact in sortedContacts"
                :key="contact.id"
                class="border-b border-n-weak hover:bg-n-alpha-2 cursor-pointer transition-colors border-l-2 border-l-transparent hover:border-l-n-brand"
                :class="{
                  'bg-n-alpha-2': selectedContactIds.includes(contact.id),
                }"
                @click="handleRowClick(contact)"
              >
                <td class="py-3 ltr:pr-4 rtl:pl-4 w-10" @click.stop>
                  <Checkbox
                    :model-value="selectedContactIds.includes(contact.id)"
                    @change="toggleContactSelection(contact.id)"
                  />
                </td>
                <td class="py-3 ltr:pr-4 rtl:pl-4">
                  <span
                    class="text-sm font-medium text-n-slate-12 truncate block"
                    >{{ contact.name }}</span>
                </td>
                <td class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4 w-48">
                  <span class="text-sm text-n-slate-11 truncate block">{{
                    contact.email || '—'
                  }}</span>
                </td>
                <td class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4">
                  <span class="text-sm text-n-slate-11 truncate block">{{
                    contact.company?.name || '—'
                  }}</span>
                </td>
                <td class="hidden lg:table-cell py-3 ltr:pr-4 rtl:pl-4">
                  <span class="text-sm text-n-slate-11 truncate block">{{
                    contact.phone_number || '—'
                  }}</span>
                </td>
                <td class="py-3 ltr:pr-4 rtl:pl-4">
                  <span
                    v-if="getStageName(contact.pipeline_stage_id)"
                    class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-xs font-medium text-n-slate-12"
                    :style="{
                      backgroundColor:
                        getStageColor(contact.pipeline_stage_id) + '20',
                    }"
                  >
                    <span
                      class="w-1.5 h-1.5 rounded-full flex-shrink-0"
                      :style="{
                        backgroundColor: getStageColor(
                          contact.pipeline_stage_id
                        ),
                      }"
                    />
                    {{ getStageName(contact.pipeline_stage_id) }}
                  </span>
                  <span v-else
class="text-xs text-n-slate-11 italic"
                    >Unassigned</span>
                </td>
                <td class="hidden lg:table-cell py-3 ltr:pr-4 rtl:pl-4">
                  <span class="text-sm text-n-slate-11">{{
                    formatDate(contact.last_activity_at)
                  }}</span>
                </td>
                <td class="hidden md:table-cell py-3 ltr:pr-4 rtl:pl-4">
                  <span class="text-sm text-n-slate-11">{{
                    formatDate(contact.created_at)
                  }}</span>
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </template>

    <!-- Manage Stages modal (admin only) -->
    <StageManagementModal v-model:show="showManageStages" />

    <!-- Contact Sidebar -->
    <ContactSidebar
      v-if="isSidebarOpen && selectedContact"
      :contact="selectedContact"
      @close="isSidebarOpen = false"
      @stage-change="handleSidebarStageChange"
    />

    <!-- Bulk Action Bar -->
    <Transition
      enter-active-class="transition-transform duration-300 ease-out"
      enter-from-class="translate-y-8 opacity-0"
      enter-to-class="translate-y-0 opacity-100"
      leave-active-class="transition-transform duration-200 ease-in"
      leave-from-class="translate-y-0 opacity-100"
      leave-to-class="translate-y-8 opacity-0"
    >
      <div
        v-if="showBulkActionBar"
        class="fixed bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-4 bg-white border border-n-weak rounded-xl px-5 py-3 shadow-lg z-50"
      >
        <span class="text-sm font-medium text-n-slate-12">{{ selectedCount }} contact{{
            selectedCount !== 1 ? 's' : ''
          }}
          selected</span>
        <div class="h-4 w-px bg-n-weak" />
        <div class="relative">
          <OnClickOutside @trigger="isMoveStageOpen = false">
            <Button
              variant="outline"
              color="slate"
              size="sm"
              icon="i-lucide-arrow-right"
              label="Move to stage"
              @click="isMoveStageOpen = !isMoveStageOpen"
            />
            <DropdownMenu
              v-if="isMoveStageOpen"
              :menu-items="bulkStageOptions"
              class="absolute left-0 bottom-full mb-2 z-50"
              @action="handleBulkStageChange"
            />
          </OnClickOutside>
        </div>
        <Button
          variant="outline"
          color="red"
          size="sm"
          icon="i-lucide-trash-2"
          label="Delete"
          @click="bulkDelete"
        />
        <button
          class="flex items-center justify-center w-7 h-7 rounded-full hover:bg-n-alpha-2 text-n-slate-8 hover:text-n-slate-12 transition-colors"
          @click="clearSelection"
        >
          <span class="i-lucide-x size-4" />
        </button>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.leads-index {
  height: calc(100vh - 4rem);
  overflow: hidden;
}

.leads-list-table {
  height: calc(100vh - 10rem);
}
</style>
