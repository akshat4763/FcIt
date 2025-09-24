<script lang="ts">
import * as Breadcrumb from "$lib/components/ui/breadcrumb/index.js";
import { Button } from "$lib/components/ui/button/index.js";
import * as Dialog from "$lib/components/ui/dialog/index.js";
import * as Sidebar from "$lib/components/ui/sidebar/index.js";
import CalendarAttendanceCalculator from "./calendar-attendance-calculator.svelte";

const data = {
  nav: [
    { name: "Current Attendance", icon: "calculator" },
    { name: "Calendar Planner", icon: "calendar" },
    { name: "Reports", icon: "chart" },
    { name: "Settings", icon: "settings" },
  ],
};

let open = $state(true);
let activeTab = $state("Calendar Planner");
</script>

<Dialog.Root bind:open>
  <Dialog.Trigger>
    {#snippet child({ props })}
      <Button size="sm" {...props}>Open FcIt Tools</Button>
    {/snippet}
  </Dialog.Trigger>
  <Dialog.Content
    class="overflow-hidden p-0 md:max-h-[600px] md:max-w-[900px] lg:max-w-[1200px]"
    trapFocus={false}
  >
    <Dialog.Title class="sr-only">FcIt Attendance Tools</Dialog.Title>
    <Dialog.Description class="sr-only">Comprehensive attendance planning and tracking tools.</Dialog.Description>
    <Sidebar.Provider class="items-start">
      <Sidebar.Root collapsible="none" class="hidden md:flex">
        <Sidebar.Content>
          <Sidebar.Group>
            <Sidebar.GroupContent>
              <Sidebar.Menu>
                {#each data.nav as item (item.name)}
                  <Sidebar.MenuItem>
                    <Sidebar.MenuButton
                      isActive={item.name === activeTab}
                      onclick={() => activeTab = item.name}
                    >
                      {#snippet child({ props })}
                        <button {...props} class="w-full text-left">
                          <div class="flex items-center gap-2">
                            {#if item.icon === "calculator"}
                              <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z" />
                              </svg>
                            {:else if item.icon === "calendar"}
                              <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                              </svg>
                            {:else if item.icon === "chart"}
                              <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
                              </svg>
                            {:else}
                              <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                              </svg>
                            {/if}
                            <span>{item.name}</span>
                          </div>
                        </button>
                      {/snippet}
                    </Sidebar.MenuButton>
                  </Sidebar.MenuItem>
                {/each}
              </Sidebar.Menu>
            </Sidebar.GroupContent>
          </Sidebar.Group>
        </Sidebar.Content>
      </Sidebar.Root>
      <main class="flex h-[550px] flex-1 flex-col overflow-hidden">
        <header
          class="flex h-16 shrink-0 items-center gap-2 transition-[width,height] ease-linear group-has-[[data-collapsible=icon]]/sidebar-wrapper:h-12"
        >
          <div class="flex items-center gap-2 px-4">
            <Breadcrumb.Root>
              <Breadcrumb.List>
                <Breadcrumb.Item class="hidden md:block">
                  <Breadcrumb.Link href="#">FcIt Tools</Breadcrumb.Link>
                </Breadcrumb.Item>
                <Breadcrumb.Separator class="hidden md:block" />
                <Breadcrumb.Item>
                  <Breadcrumb.Page>{activeTab}</Breadcrumb.Page>
                </Breadcrumb.Item>
              </Breadcrumb.List>
            </Breadcrumb.Root>
          </div>
        </header>
        <div class="flex flex-1 flex-col gap-4 overflow-y-auto p-4 pt-0">
          {#if activeTab === "Calendar Planner"}
            <CalendarAttendanceCalculator />
          {:else if activeTab === "Current Attendance"}
            <div class="text-center py-8">
              <h3 class="text-lg font-semibold mb-2">Current Attendance Calculator</h3>
              <p class="text-muted-foreground">Calculate your current attendance percentage</p>
              <div class="mt-4">
                <div class="bg-muted/50 aspect-video max-w-md mx-auto rounded-xl flex items-center justify-center">
                  <span class="text-muted-foreground">Current Attendance Component</span>
                </div>
              </div>
            </div>
          {:else if activeTab === "Reports"}
            <div class="text-center py-8">
              <h3 class="text-lg font-semibold mb-2">Attendance Reports</h3>
              <p class="text-muted-foreground">View detailed attendance analytics and reports</p>
              <div class="mt-4">
                <div class="bg-muted/50 aspect-video max-w-md mx-auto rounded-xl flex items-center justify-center">
                  <span class="text-muted-foreground">Reports Component</span>
                </div>
              </div>
            </div>
          {:else if activeTab === "Settings"}
            <div class="text-center py-8">
              <h3 class="text-lg font-semibold mb-2">Application Settings</h3>
              <p class="text-muted-foreground">Configure your FcIt application preferences</p>
              <div class="mt-4">
                <div class="bg-muted/50 aspect-video max-w-md mx-auto rounded-xl flex items-center justify-center">
                  <span class="text-muted-foreground">Settings Component</span>
                </div>
              </div>
            </div>
          {/if}
        </div>
      </main>
    </Sidebar.Provider>
  </Dialog.Content>
</Dialog.Root>